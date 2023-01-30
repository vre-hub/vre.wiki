The following contains the infrastructure documentation.

# Openstack Kubernetes Cluster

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


# IaC

:warning: **The OpenStack terraform provider does not support changes to existing resources. Every change will result in a replacement operation!**