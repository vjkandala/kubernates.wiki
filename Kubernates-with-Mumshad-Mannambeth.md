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

Master VS Worker Node : 
* master server has the kube API server and that is what makes it a master and Kubelet agent that is responsible for interacting with a master.
* Master has etcd where all health information is stored about the node.
* Master has controller and Scheduler 

Kubectl : The kubectl tool is used to deploy and manage applications on a Kubernetes cluster. to get cluster information, to get the status of other nodes in the cluster and to manage many other things.

Pods : single instance of an application.

YML in kubernates : 

* API version : version of the Kubernetes API you're using to create the objects.
* Kind : The kind refers to the type of object we are trying to create which in this case happens to be a POD.
  * Type of Kind - POD,Service, ReplicaSet, Deployment
* Metadata : data about the object like its name labels etc. 
* Spec: additional information to Kubernetes pertaining to that object.

Replication Controller vs Replication sets : 
* Replication Controller ensures that a specified number of pod replicas are running at any one time
* Replication controller is the older technology that is being replaced by replicas set properly.

Services : 
* services that enable connectivity between these groups of parts.
* For example, our application has groups of parties running various sections, such as a group for serving front end load to users and other groups for running back and processes, and a third group connecting, services help in connecting between these.
* Service Type : 
 * Node Port : the service makes an internal port accessible on a port on the node.
 * CluserIP : service creates a virtual IP inside the cluster to enable communication between different services, such as a set of front end servers to 
   a set of backend servers.
 * Load Balancers :  it positions a load balancer for our application in supported cloud providers.
