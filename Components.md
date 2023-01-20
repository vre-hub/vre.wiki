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

