# Repository Structure

The repo is designed to be a Monorepo, containing all relevant files to this project:

* `.github`: Workflows
* `adm` additonal configuration files
* `iac`: Infrastructure as Code
    * `scripts`: Scripts used for the infrastructure
    * `secrets`: sealed secrets
        * `tmp_local_secrets`: not tracked dir for local secrets to work with the scripts
    * `tf`: Terraform files
        * `cluster`: Cluster main files
        * `modules`: Terraform modules used in the cluster

## Cluster Setup

### Terraform

All resources are created via [Terraform](https://www.terraform.io/), see more details [here](https://github.com/cern-vre/cern-vre/wiki/Infrastructure#iac).

### Namespaces

| Namespace | Description |
| --- | --- |
| shared-services | Namespace for shared resources |
| rucio | Namespace for rucio resources |
| monitoring | Namespace for monitoring resources |
