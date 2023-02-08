The following contains detailed information on the installed cluster components.

# Installing and configuring Rucio

[Rucio](https://github.com/rucio) is installed via its helm chart through IaC (terraform). The CERN VRE `tf` and `values` YAML files can be used as a template for the initial setup. The helm charts should be installed one after the other, first the Rucio server, then daemons and then the UI and probes if required.

Additional steps to be taken are:
* Creation of certificates and corresponding cluster secrets in `script/create_rucio_secrets.sh`. 
* Creation of a database and corresponding DB connect string cluster secret
* Bootstrapping of the database with the Rucio DB init container
  > keep in mind that when installing the daemons chart, the DB will be connected to different services. In the case of the Database On Demand at CERN, the maximum number of DB connections is limited to 100, so you have to set the limit on the [database.pool_size](https://github.com/rucio/helm-charts/blob/master/charts/rucio-daemons/values.yaml#L474).
* Creation of FTS either long proxy or cert and key cluster secrets for the FTS renewal cronjob to run and create the required x509 proxy
  > look at [this issue](https://github.com/rucio/containers/issues/215) that automatises the process and requires you to provide the certificate cert, key and password in order to automatise the proxy creation and inject it into the cluster. 
* Connection to any third-party authentication service
* Setting up a dedicated CRIC instance to control the Rucio RSEs
* Creating RSEs in Rucio itself

Some secrets need to be created before applying the Rucio Helm charts via Terraform. A script with instructions can be found [here](code/eosc-future-cern/iac/scripts/create-rucio-secrets.sh). The secrets will be encrypted with sealed-secrets. The CERN Openstack `nginx-ingress-controller` pod in the `kube-system` namespace has a `validatingwebhookconfiguration` named `ingress-nginx-admission` that needs to be deleted in order for the nginx ingress controller to be able to reach the K8s API. 

In order to pass te database connection string to Rucio, we need to export it as a variable. Therefore, run this command locally:

```bash
$export DB_CONNECT_STRING="<set manually>"
```

## Adding RSEs to the RUCIO instance

### Abbreviations
 - `CSI`: Container-Storage-Intergace
 - `CVMFS`: Cern-VM File System
 - `PV`: Persistent Volume
 - `PVC`: Persistent Volume Claim
 - `RSE`: RUCIO SE
 - `SE`: Store Element


Before adding any RSE to the RUCIO instance:
 - Be sure that you can communicate with the endpoint: download the corresponding client to communicate with the storage and test it (explore the storage, for example).
 - Then test if you can interact with the endpoint using **Gfal** (local-SE).
 - Last check will be testing the the connection/communication between SEs using **FTS**.

### Using CRIC
To be completed

### Using rucio CLI
First of all you'll need to identify with RUCIO, f. ex, using a `rucio.cfg` file.

```bash
> export RUCIO_CONFIG=/paht/to/the/file/rucio.cfg
> rucio whoami
```

The following script fully sets up an EULAKE RSE from a `root` account

```bash
> rucio-admin rse add <RSE_NAME>
Added new deterministic RSE: RSE_NAME

> rucio-admin rse add-protocol --hostname <HOSTNAME> \
  --scheme <SCHEME> \
  --prefix <PREFIX> \
  --port <PORT> \
  --impl <IMPT>  \
  --domain-json '{"wan": {"read": X, "write": X, "delete": X, "third_party_copy_read": X, "third_party_copy_write": X}, "lan": {"read": X, "write": X, "delete": X}}' <RSE_NAME>

> rucio-admin rse set-attribute --rse <RSE_NAME> --key <KEY> --value <VALUE>
Added new RSE attribute for RSE_NAME: KEY-VALUE

# Do the same for the following attributes:

Attributes:
===========
  QOS: X
  SITE: X
  city: Missing from CRIC
  country_name: NULL
  fts: X
  greedyDeletion: X
  latitude: X
  lfn2pfn_algorithm: X
  longitude: X
  oidc_support: x
  region_code: X
  source_for_used_space: X
  verify_checksum: X

# Defining storage for the RSE
> rucio-admin account set-limits <ACCOUNT> <RSE_NAME> <LIMIT>
> rucio-admin rse set-limit <RSE_NAME> MinFreeSpace <LIMIT>

# Once you hava added at least 2 SEs, you can set up the distances between the SEs. This can be done in a single direction, if intented.
> rucio-admin rse add-distance --distance <distance> --ranking <ranking> <RSE-1> <RSE-2>

```

## CVMFS

To date, the test have been done on a small cluster (1 master + 2 workers) using CERN openstack **without** CVMFS driver.

If note created through the OpenStack GUI, you can create the cluster as follows.
```bash
> openstack coe cluster create cvmfs-test \
    --keypair lxplus \
    --cluster-template kubernetes-1.21.1-3 \
    --master-count 1 \
    --master-favor m2.medium \
    --node-count 2 \
    --falvor m2.medium \
    --merge-labels \
    --labels cern_enabled=true \
    --labels cvmfs_enabled=false \         # <<<<<<<<<<
    --labels cvmfs_storage_driver=false \
    --labels eos_enabled=true \
    --labels monitoring_enabled=true \
    --labels metrics_server_enabled=true \
    --labels ingress_controller=nginx \
    --labels logging_producer=eosc-future \
    --labels logging_installer=helm \
    --labels logging_include_internal=true \
    --labels grafana_admin_passwd=admin \
    --labels keystone_auth_enabled=true \
    --labels auto_scaling_enabled=true \
    --labels min_node_count=1 \
    --labels max_node_count=2

```

The documentation followed is 
 - [cvmfs-csi](https://github.com/cvmfs-contrib/cvmfs-csi) repository and
 - This [presentation](https://indico.cern.ch/event/1079490/contributions/4949462/attachments/2507133/4308160/slides-cvmfs-csi.pdf) (CSI Driver for CernVM-FS at the `CernVM-FS Workshop 2022 Amsterdam`) + [video-tutorial](https://asciinema.org/a/LuDog1Y7VshFJhtwcnDVKHbhT).

To enable v2.0 of the driver and create a pod that it's able to see CVMFS

```shell
> git clone git@github.com:cvmfs-contrib/cvmfs-csi.git
> cd examples
# Install Helm chart
> helm repo add cern https://registry.cern.ch/chartrepo/cern
> helm repo update
> helm install cvmfs cern/cvmfs-csi

WARNING: Kubernetes configuration file is group-readable. This is insecure. Location: /root/.kube/config_cvmfs-test
WARNING: Kubernetes configuration file is world-readable. This is insecure. Location: /root/.kube/config_cvmfs-test
NAME: cvmfs
LAST DEPLOYED: Fri Jan  6 10:31:21 2023
NAMESPACE: default
STATUS: deployed
REVISION: 1
TEST SUITE: None

> kubectl get all -n default
NAME                                                    READY   STATUS    RESTARTS   AGE
pod/cvmfs-cvmfs-csi-controllerplugin-7d8b4cfdfb-jwcwv   2/2     Running   0          107s
pod/cvmfs-cvmfs-csi-nodeplugin-ksb4p                    2/2     Running   0          107s
pod/cvmfs-cvmfs-csi-nodeplugin-wzt5j                    2/2     Running   0          107s

NAME                 TYPE        CLUSTER-IP   EXTERNAL-IP   PORT(S)   AGE
service/kubernetes   ClusterIP   10.254.0.1   <none>        443/TCP   51m

NAME                                        DESIRED   CURRENT   READY   UP-TO-DATE   AVAILABLE   NODE SELECTOR   AGE
daemonset.apps/cvmfs-cvmfs-csi-nodeplugin   2         2         2       2            2           <none>          107s

NAME                                               READY   UP-TO-DATE   AVAILABLE   AGE
deployment.apps/cvmfs-cvmfs-csi-controllerplugin   1/1     1            1           107s

NAME                                                          DESIRED   CURRENT   READY   AGE
replicaset.apps/cvmfs-cvmfs-csi-controllerplugin-7d8b4cfdfb   1         1         1       107s



> kubectl apply -f volume-storageclass-pvc.yaml
storageclass.storage.k8s.io/cvmfs created
persistentvolumeclaim/cvmfs created

# Check the creation of the PVC
> kubectl get pvc
NAME    STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   AGE
cvmfs   Bound    pvc-36156bcb-558c-429c-9cf1-6261375ece20   1          ROX            cvmfs          55s


# We create a deployment
> kubectl apply -f deployment-all-repos.yaml
deployment.apps/cvmfs-all-repos created

# We can check what do we exactly see by connecting to this pod
> kubectl exec -it cvmfs-all-repos -- /bin/sh
## Inside the container
>> cd /my-cvmfs
>> cd atlas.cern.ch
>> cd cms.cern.ch
>> cd alice.cern.ch
>> cd ile.desy.de # --> This won't work 
# Adding DESY conf

```
 - Adding DESY CVMFS conf: follow tutorial on this [link](https://github.com/cvmfs-contrib/cvmfs-csi/blob/master/docs/how-to-use.md#adding-cvmfs-repository-configuration)

```bash
# Check that now you can see DESY CVMFS stuff
> kubectl exec -it cvmfs-all-repos -- ls -l /my-cvmfs/ilc.desy.de
>> cd /my-cvmfs
>> ls ilc.desy.de
clic              initILCSOFT.sh    setup_sidsoft.sh  sw
ilcsoft           key4hep           sidsoft           test
```

