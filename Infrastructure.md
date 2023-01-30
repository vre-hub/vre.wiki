The following contains the infrastructure documentation.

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

:warning: **The OpenStack terraform provider does not support changes to existing resources. Every change will result in a replacement operation!**