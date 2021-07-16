TechWorld with Nana : https://www.youtube.com/channel/UCdngmbVKX1Tgre699-XLlUA

What is Kubernates  ?
* Container Orchestration tool and developed by google.
* Helps you manage containerized application in different deployment environments.(Physical, Virtual Machine, cloud or hybrid cloud)

what type of kubernates solves problem ? 
* Moving to microservices world we have many containers, managing 1000's of containers is big headache, this is where kubernates comes into picture.
* Solves problems like : Features of Kubernates
* * High Availability or no downtime 
* * Scalability or High Performance
* * Disaster recovery or backup and restore

Kubernates Components : 
* Pod 
  - Smallest unit of K8s
  - Abstraction over the container
  - Usually 1 application per pod
  - Each Pod get its own IP Address so that it can communicate with the other Pod.
* Service
  - Acts like load balancer 
  - Permanent IP Address
  - Lifecycle of Pod and service not connected.
  - Even if PODS dies, service stays 
  - Application POD needs to be accessible via browser through **External Services** 
  - DB POD shouldnt be accessible - **Internal Services**
* Config Maps
  - External configuration to your application
  - contains config like database url 
  - Dont put user and password in config Maps
* Secrets 
  - Used to store credentails, certificate.
* Deployment 
  - Another Abstraction of PODS, you can scale up or down or create replica.
* Volume : 
  - Attaches the physical storage(Cloud Storage or local storage) to the POD.
* Replica 
  - Copies of PODS
  - DB can't be replicated because it has state i.e data it can handled by **Statefulset**

Kubernates - worker machine in k8s cluster
  - Each node has multiple pods in it
  - 3 Node processor should be available in k8s nodes 
  - - Container Runtime ex: Docker
  - - Kubelet : Communicates with the container runtime and nodes, assigns CPU and Memory to PODS, even restarts or STOP pods.
  - - Kube proxy : kube-proxy manages forwarding of traffic from services to PODS.
  - Master Node has 4 Processors
  - - **API Server(Cluster Gateway) **
  - - - If we want to deploy any app, we interact with the API Server
  - - - Acts like gate keeper for authentication 
  - -  **Scheduler **
  - - - Decides where to run the POD in the node  , FLOW - SCHEDULE A POD -> API SERVER -> SCHEDULER
  - - **Controller Manager **
  - - - Whenever if any PODS dies and needs to be identified and to be rescheduled
  - - ETCD 
  - - - CLuster brain and Key value store 
  - - - Every change gets saved here - like POD is killed or what resources are available

MiniKube - Single Node where Master Processes and worker node processes are installed.

KubeCTL - command line tool for K8s.

Layers of Abstraction : 
* Deployment manages a Replicaset manages a POD which is abstraction of running container


