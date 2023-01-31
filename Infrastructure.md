The following contains the infrastructure documentation.

# GitOps cluster documentation
In these [docs](https://datalake-rucio.docs.cern.ch/) you will be able to find documentation about
 - How to authenticate using the ESCAPE IAM service / OpenID tokens.
   - How to get and upload a x509 certificate to your IAM account.
 - Quickstart with RUCIO CLI basic commands.
   - How to explore the ESCAPE Data Lake, upload files and create scopes.
 - Documentation about the Reana - Rucio integration.
 - Basic documentation on the GitOps monitoring infra.

# Openstack Kubernetes Cluster

## Secrets Management

Create a sealed secret file running the command below:

```bash
kubectl create secret generic secret-name --dry-run=client --from-literal=foo=bar -o [json|yaml] | \
kubeseal \
    --controller-name=sealed-secrets-controller \
    --controller-namespace=kube-system \
    --format yaml > mysealedsecret.[json|yaml]

kubectl create -f mysealedsecret.[json|yaml]
```

## Service

There are two ways to expose as service to the intranet or internet (with firewall opening) (at CERN):

**Option A:** `LoadBalancer`

The LoadBalancer is created automatically (see [LBaas CERN](https://clouddocs.web.cern.ch/networking/load_balancing.html) and [LBaaS](https://docs.openstack.org/mitaka/networking-guide/config-lbaas.html)) after that the URL needs to set as a description:

```bash
openstack loadbalancer set --description my-domain-name mylb
```

**Option B:** `NodePort` and `Ingress`, this requires several worker nodes set with `role=ingress`:

```bash
kubectl label <node-name> role=ingress
kubectl label <node-name> role=ingress
```

Some useful commands:

```bash
openstack loadbalancer list
openstack loadbalancer show <lb>
openstack server list
openstack server show <server>
openstack server unset --property <property> <server>
openstack server show <name>
```

# IaC

Infrastructure as code is used to create cluster resources. We use terraform as an IaC tool. The used terraform providers are listed below. 

## Terraform

Terraform supports many different [providers](https://registry.terraform.io/browse/providers) that can be used to create resources for a specific component like OpenStack, Helm, or K8s.

Terraform is very well documented and supported, please read through the [docs](https://developer.hashicorp.com/terraform/docs) if you're new to Terraform.

### Terraform Providers

#### Terraform OpenStack Provider

:warning: **The OpenStack terraform provider does not support changes to existing resources. Every change will result in a replacement operation!**

#### Terraform Helm Provider

The [Terraform Helm provider](https://registry.terraform.io/providers/hashicorp/helm/latest/docs/resources/release) supports two ways of declaring Helm Chart values, either by `values` file:

```hcl
  values = [
    "${file("rucio/values-server.yaml")}"
  ]
```

or by setting single values:

```hcl
  set {
    name = "config.database.default"
    value = data.kubernetes_secret_v1.rucio_db_secret.data.dbconnectstring
  }
```

so an entire Helm Chart definition with Terraform could look like this:

```hcl
resource "helm_release" "rucio-server-chart" {
  name       = "rucio-server-${var.resource-suffix}"
  repository = "https://rucio.github.io/helm-charts"
  chart      = "rucio-server"
  version    = "1.30.0"
  namespace  = var.ns-rucio

  values = [
    "${file("rucio/values-server.yaml")}"
  ]

  set {
    name = "config.database.default"
    value = data.kubernetes_secret_v1.rucio_db_secret.data.dbconnectstring
  }
}
```

# DBs

## DBeaver

### Connect to the GitOps DB

 - Download the DBeaver
 - Credentials can be found in the CERN VRE `tbag` in `aiadm`
 - Open `DBeaver` > tab `Database` > `New database connection` > `Oracle`
   - Complete the following fields with the information found in `tbag`: `Host`, `Port`, `Database (service Name)`, `Username` and `Password`.
   
