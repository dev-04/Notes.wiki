## Kubernetes Objects

Pods - are containers that run in nodes <br>
Nodes - each server is a Kubernetes Node <br>
Service - <br>
Service Accounts - <br>

#### Command that helps to list all the resources in a Kubernetes cluster
kubectl api-resources -o name

#### Command that helps to list details around all the object
kubectl get [object-name] (object-name : can be either be pods,node etc.)

#### Command that helps to list details around a specific node
kubectl describe node <node-name>



## Creating a Pod
Pod - basic building block of any application running in Kubernetes. A pod consists of one or more containers and a set of resources shared by those containers

#### Command that helps you to create a pod
kubectl create -f [yaml-file]

#### Command that helps you update a pod
kubectl apply -f [yaml-file]

#### Command that edit pod details
kubectl edit pod [pod-name]

#### Command that deletes the pod
kubectl delete pod [pod-name]





### Miscellaneous
Spec : Desired state of an object <br/>
Status :  Current state of an object.

