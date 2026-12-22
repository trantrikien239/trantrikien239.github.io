Kubernetes (K8s) coordinate a highly available cluster of computers that are connected to work as a single unit. A Kubernetes cluster consists of two types of resources:
- The Control Plane: coordinates the cluster
- Nodes: Workers that run applications - A VM or a physical computer

## Hello Minikube

- Create **a Cluster**: `minikube start`
- Open the **Dashboard**: `minikube dashboard`
- Create a **Deployment**: 
	- A K8s **Pod** is a group of one or more containers tied together for the purpose of administration and networking
	- A K8s Deployment checks on the health of the pod and restarts the pod's container if it terminates
	- Use `kubectl create deployment container_name ...` to create a Deployment that manage a Pod
- Create a **Service**:
	- By default, the pod is only accessible by its internal IP address within the K8s cluster
	- To make the `container_name` container accessible from outside, we have to expose the pod as a K8s service:
		- `kubectl expose deployment hello-node --type=LoadBalancer --port=8080`
- Scale an App:
	- https://kubernetes.io/docs/tutorials/kubernetes-basics/scale/scale-intro/
- 
