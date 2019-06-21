
## Concepts
### Master Components
 * kube-apiserver A component that exposes K8S API
 * kube-scheduler components that watch newly created pods with NO nodes assigned, and select nodes to run them 
on.
 * kube-controller-manager 
   * replication-controller
   * Node controller 
   * Endpoints Controller
   * Service Account & Token Controllers
 * cloud-controller-manager interacts with underlying cloud provider

### Node Components
 * **kubelet** A K8S agent that runs on the node to make sure pods are running on that node. 
 * **kube-proxy** A network proxy that runs on the node, it is responsible for request forwarding.
 * **containter-runtime** The runtime for running containers such as Docker, rktlet,containerd

### Addon
Addon are pods and services that implements cluster features, examples:
* DNS Server
* DashBoard UI
* Container Resource Monitoring
* Cluster-Level Logging 
### Pod
A Pod represents an application instance that is running in the kubernetes cluster.
 * It is the smallest and simplest model that you can create and deploy
 * It encapsulates the applications container(s) 
   * A set of storage resources(volumes)
   * Unique IP address
   * Options on how to run the container 
   * A Pod’s contents are always co-located and co-scheduled, and run in a shared context
 * One pod may contain one or more tightly-coupled containers(advance use case)
 * It could have multiple replications created by controllers 

Pod templates are pod specifications which are included in other objects. Pod controllers will take the templates and create live pods.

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
