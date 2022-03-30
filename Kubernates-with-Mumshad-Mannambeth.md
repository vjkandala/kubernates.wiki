Kubernates  : 
* Also known as K8's and built by google.
* Need to understand two things Container and Orchestration.

Containers : why do we need containers ? Problem we call it as Matrix from Hell - Solution is Docker 

* Compatibility/Dependency
* Long setup time
* Different Dev/Test/Prod environments

what is Containers ? All below runs under the Docker runtime environment on top of Shared OS Kernal

* Processes
* Network
* Mounts

Kubernates : 

* Node : A node is a machine, physical or virtual on which Kubernetes is installed. A node is a worker machine and that is where containers will be launched by Kubernetes.
* Cluster : A Cluster is a set of nodes grouped together and multiple nodes helps in sharing load as well.
* Master Node : Master is another node with Kubernetes installed in it and is configured as a Master and in the cluster if any node fails get notified o the master.

When you install Kubernetes on a system, you're actually installing the following components : 
* API Server : The API server acts as the front end for Kubernetes. The users, management devices, command line interfaces, all talk to the API server to interact with Kubernetes cluster. 
* etcd : is a distributed reliable key value store used by Kubernetes to store all data used to manage the cluster.
* Scheduler : is responsible for distributing work or containers across multiple nodes.It looks for newly created containers and assigns them to nodes.
* controllers : are the brain behind orchestration.They are responsible for noticing and responding when nodes, containers or end points goes down.
* Container Runtime is the underlying software that is used to run containers.
* Kubelet : is the agent that runs on each node in the cluster. The agent is responsible for making sure that the containers are running on the nodes as expected. 



