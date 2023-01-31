The following contains detailed information on the installed cluster components.

# Installing and configuring Rucio

[Rucio](https://github.com/rucio) is installed via its helm chart through IaC (terraform). The CERN VRE `tf` and `values` YAML files can be used as a template for the initial setup. The helm charts should be installed one after the other, first the Rucio server, then daemons and then the UI and probes if required.

Additional steps to be taken are:
* Creation of certificates and corresponding cluster secrets
* Creation of a database and corresponding DB connect string cluster secret
* Bootstrapping of the database with the Rucio DB init container
* Creation of FTS either long proxy or cert and key cluster secrets for the FTS renewal cronjob to run and create the required x509 proxy
* Connection to any third-party authentication service
* Setting up a dedicated CRIC instance to control the Rucio RSEs
* Creating RSEs in Rucio itself

Some secrets need to be created before applying the Rucio Helm charts via Terraform. A script with instructions can be found [here](code/eosc-future-cern/iac/scripts/create-rucio-secrets.sh). The secrets will be encrypted with sealed-secrets. The CERN Openstack `nginx-ingress-controller` pod in the `kube-system` namespace has a `validatingwebhookconfiguration` named `ingress-nginx-admission` that needs to be deleted in order for the nginx ingress controller to be able to reach the K8s API. 

In order to pass te database connection string to Rucio, we need to export it as a variable. Therefore, run this command locally:

```bash
$export DB_CONNECT_STRING="<set manually>"
```

## Adding RSEs to the RUCIO instance

Before adding any RSE to the RUCIO instance:
 - Be sure that you can communicate with both 

### Using CRIC
To be completed

### Using rucio CLI
The following
