The following contains detailed information on the installed cluster components, i.e. Rucio, Reana, Jupyterhub, Dask, CVMFS. 

# Rucio

[Rucio](https://github.com/rucio) is installed via its helm chart through IaC (terraform). The CERN VRE `tf` and `values` YAML files can be used as a template for the initial setup. The helm charts should be installed one after the other, first the Rucio server, then daemons and then the UI and probes if required. Note that some secrets containing host certificates for the servers need to be applied to the cluster BEFORE installing the helm charts. 

## 1. Certificates and secrets 

Some secrets need to be created before applying the Rucio Helm charts via Terraform. A script with instructions can be found [here](https://github.com/cern-vre/cern-vre/blob/main/iac/scripts/create_rucio_secrets.sh). 
In order to generate the host certificates, head to the [CERN CA](https://ca.cern.ch/ca/host/Request.aspx?template=ee2host) website and create new grid host certificates for the main server, for the auth server, for the webui, specifying your desired DAN names (ours are vre-rucio.cern.ch, vre-rucio-auth.cern.ch, vre-rucio-ui.cern.ch).
The secrets will be encrypted with **sealed-secrets**. The CERN Openstack `nginx-ingress-controller` pod in the `kube-system` namespace has a `validatingwebhookconfiguration` named `ingress-nginx-admission` that needs to be deleted in order for the nginx ingress controller to be able to reach the K8s API. 

## 2. Database
* requesting a DBOD instance at CERN (postgres better than Oracle)
* configure psql to connect and mange it
* In order to pass the database connection string to Rucio, we need to export it as a variable. Therefore, run this command locally:
```bash
$export DB_CONNECT_STRING="<set manually>"
```
Create a secret named `${helm_release}db-secret` in the cluster. 
* Bootstrapping of the database with the [Rucio DB init container](https://github.com/rucio/containers/tree/master/init). 
  > keep in mind that when installing the daemons chart, the DB will be connected to different services. In the case of the Database On Demand at CERN, the maximum number of DB connections is limited to 100, so you have to set the limit on the [database.pool_size](https://github.com/rucio/helm-charts/blob/master/charts/rucio-daemons/values.yaml#L474).

## 3. FTS - File Transfer Service 
Creation of FTS either long proxy or cert and key cluster secrets for the FTS renewal cronjob to run and create the required x509 proxy
  > look at [this issue](https://github.com/rucio/containers/issues/215) that automatises the process and requires you to provide the certificate cert, key and password in order to automatise the proxy creation and inject it into the cluster. 

## 4. Terraform apply
Apply the Rucio helm charts by f[providing your specific values.yaml files stored in the /rucio repo. 

## 5. Authentication
Connection to any third-party authentication service, in this case the [ESCAPE-IAM](https://iam-escape.cloud.cnaf.infn.it/) instance. 
The authentication is managed through OIDC tokens. 
To achieve the users' authentication to the VRE Rucio instance. a connection between IAM and Rucio needs to be achieved. We are managing the Rucio instance, while the IAM instance is managed by CNAF admins. 
The set-up is straight forward. Before starting, you need to have:
- The Rucio servers (main+auth) running, as described in the [Rucio server chart](https://github.com/cern-vre/cern-vre/blob/main/iac/tf/cluster/rucio/values-server.yaml). Apply these to your K8s cluster via Terraform and check that the service gets created correctly. 
- Your Rucio DB needs to be already [initiated correctly](https://github.com/rucio/containers/tree/master/init). 

Once you have this ready, register two new clients from the [MitreID IAM bashboard](https://iam-escape.cloud.cnaf.infn.it/dashboard#!/clients). You can name them however you want, mine are:
1. `cern-vre-rucio-admin` is the** ADMIN** client. 
2. `cern-vre-rucio-auth` is the **AUTH **client. 
For each of them, you have a client-id and a client-secret, and you can generate a 'registration access token'. Create a new idpsecret.json file and populate it as follows:

```
{
  
    "escape": {
      
      "issuer": "https://iam-escape.cloud.cnaf.infn.it/",
  
      "redirect_uris": [
        "https://vre-rucio-auth.cern.ch/auth/oidc_code",
        "https://vre-rucio-auth.cern.ch/auth/oidc_token"
      ],
  
      "client_id": "<AUTH-client-id>",
      "registration_access_token": "<**AUTH**-client-token>",
      "client_secret": "<AUTH-client-secret>",
  
      "SCIM": {
        "client_id": "<ADMIN-client-id>",
        "grant_type": "client_credentials",
        "registration_access_token": "<ADMIN-client-token>",
        "client_secret": "<ADMIN-client-secret>"
      }
  
    }
  
  }
```
After having injected this secret as a `helm_release_name`-idpsecrets as stated [here](https://github.com/cern-vre/cern-vre/blob/main/iac/scripts/idpsecrets-iam-rucio-sync.sh), you need to add the `config.oidc` and the `additionalSecrets.idpsecrets` sections in the values.yaml of the server and daemons, if you haven't already done so. 

Last step is to run the iam-rucio-sync.py script, ideally as a cronjob, in a container that has both server and client modules installed. This will populate the `accounts` table of the DB with all the IAM ESCAPE accounts. You can test run it from the  Rucio server pod by entering into the shell and executing the code as described in the [containers](https://github.com/cern-vre/containers/tree/main/iam-rucio-sync) repo. 

When you now run the command 'rucio whoami' by providing a rucio.cfg that is similar to this:

```
[client]
rucio_host = https://vre-rucio.cern.ch:443
auth_host = https://vre-rucio-auth.cern.ch:443
ca_cert = /etc/pki/tls/certs/CERN-bundle.pem
auth_type = oidc
account = <your_IAM_account>
oidc_audience = rucio
oidc_scope = openid profile wlcg.groups fts:submit-transfer
request_retries = 3
oidc_issuer = escape
oidc_polling = true
auth_oidc_refresh_activate = true
# oidc_audience = rucio
oidc_scope = openid profile offline_access wlcg wlcg.groups

[policy]
permission = escape
schema = escape  
lfn2pfn_algorithm_default = hash 
```

The server should prompt you with a link to generate the token to authenticate to the instance. 

### Bearer token

When you authenticate with tokens, the OAuth method is described on the [Bearer token](https://auth0.com/docs/secure/tokens/access-tokens) documentation. The token gets stored in the directory `/tmp/root/.rucio_root/`, and you can export it with:

```
export tokenescape=<content_of_your_authe_token_file>
```

Inspect it with:

```
curl -s -H "Authorization: Bearer $tokenescape" https://iam-escape.cloud.cnaf.infn.it/userinfo | jq .
```

## 6. RSEs - Rucio Storage Elements 

If you want, you can use CRIC to better manage your RSEs, but for now we are setting them up manually. 
If you want a quick overview of commands to run to add and set up a new RSE, execute the [rucio-add-rse.sh script](https://github.com/cern-vre/cern-vre/blob/main/iac/scripts/rucio-add-rse.sh). 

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
  lfn2pfn_algorithm: hash
  longitude: X
  oidc_support: x
  region_code: X
  source_for_used_space: X
  verify_checksum: X

# Defining storage for the RSE
> rucio-admin account set-limits <ACCOUNT> <RSE_NAME> <LIMIT>
> rucio-admin rse set-limit <RSE_NAME> MinFreeSpace <LIMIT>

# Once you have added at least 2 SEs, you can set up the distances between the SEs. This can be done in a single direction, if intented.
> rucio-admin rse add-distance --distance <distance> --ranking <ranking> <RSE-1> <RSE-2>

```
### A few remarks
- `lfn2pfn_algorithm` attribute needs to be set to `hash`. 
- country code needs to be a 2 letter code, not more. 
- `oidc_support` does not affect user authentication, upload or download, but only transfers and rules. [Here](http://rucio.cern.ch/documentation/installing_server/#configuration-for-daemons) the documentation in more details. The root account needs to be well configured with it, otherwise the reaper daemon will throw OIDC errors when deleting.
- `greedyDeletion` needs to be studied, but it is better for the moment to keep it to `True`, so that the reaper actually deletes the files. 

### Deletion 
Sometimes, it will be convenient to delete an RSE fromt he Data Lake. In order to do so, the RSE needs to be completely empty. 
To check if it is, run

```rucio list-rse-usage <rse_name>```

 To see which datasets are ont he RSE:

```rucio list-datasets-rse <rse_name>```

If you know the account that uploaded data on the RSE:

```rucio list-rules –-account=<account_name>```

Access the DB, for example with psql, and execute the query:

`SELECT * FROM replicas WHERE rse_id ='<rse_id>';`

And check if there are still some files there. In general, if `lock_cnt` is 0 and `tombstone` is in the past, the `reaper` daemon should delete the file! To do so, run: 

`rucio erase <DID>`

This operation is asyncronous, and first deletes all the replicas associated to the DID until the file completely disappears from the DB. 
To delete all the replicas associated to one rule, use:

```
rucio delete-rule --purge-replicas --all <rule_id>
```

Sometimes you might want to delete an RSE from your Rucio DB. This can happen is:
- the site is already gone (a partner institutions has decommissioned it)
- you lost access to it

To do so, use the `--schema mock` on the RSE with the following command: 
```
rucio-admin rse add-protocol --hostname example.com --scheme mock --prefix / --port 0 --impl rucio.rse.protocols.mock.Default <rse_name>
```

## 7. Monitoring

The hermes Rucio daemon takes care of the messages on the VRE operations for file transfer, upload and download. These messages are useful to pass them to monitoring dashboard such as Grafana. Here are some initial useful links: 

- CERN messaging and monitoring guide: https://mig-user.docs.cern.ch/index.html
- dashmb queue monitoring: https://monit-grafana.cern.ch/d/client/client?from=now-30d&orgId=32&to=now&var-client=eosc.rucio.events&var-cluster=dashb&var-rp=one_month&refresh=5m&var-host=All
- FTS monitoring cern (ESCAPE VO): https://monit-grafana.cern.ch/d/CIjJHKdGk/fts-transfers?orgId=20&var-group_by=vo&var-bin=1d&var-vo=escape&var-src_country=All&var-dst_country=All&var-src_site=All&var-dst_site=All&var-fts_server=All&var-protocol=All&var-staging=All&var-include=
- Monitoring Rucio presentation: https://indico.cern.ch/event/844100/contributions/3560556/attachments/1909111/3153979/monitoring-rucio.pdf
- Monit-timber where messages get pushed: https://monit-timber.cern.ch/dashboards/app/discover?#/?_g=(filters:!(),refreshInterval:(pause:!t,value:0),time:(from:now-15m,to:now))&_a=(columns:!(_source),filters:!(),index:ccd447e0-e012-11ec-adc7-7bddd87abd17,interval:auto,query:(language:kuery,query:''),sort:!()) 


# CVMFS - CERN-VM File System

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

# Reana
complete 
# Jupyterhub
complete 
# Dask 
complete 

#### Abbreviations
 - `CSI`: Container-Storage-Intergace
 - `PV`: Persistent Volume
 - `PVC`: Persistent Volume Claim
 - `SE`: Storage Element