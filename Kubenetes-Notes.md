## Create Cluster

## Commands
* connect to cluster in goole cloud CLI
```shell
gcloud container clusters get-credentials ignite-cluster-1 --zone us-central1-a --project vernal-tracer-229402
```
* Get nodes in the cluster
```shell
kubectl get nodes


```

```shell
```


* Get RBAC
```shell
kubectl create clusterrolebinding cluster-admin-binding \
  --clusterrole cluster-admin --user [YOUR_email_address]
# create name space
kubectl create -f ignite-namespace.yaml
```
