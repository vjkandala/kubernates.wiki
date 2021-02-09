Kubernates or k8s both are same.

https://medium.com/faun/kubernetes-basics-for-new-users-d57fdf85adba - Kubernates Basics 

Trie Tree Technologies

- Container Orgestration 

- VM is heavy weight and Kubernates is light weight

- Dockers - Community(Free) and Enterprise Edition(License) - Combination of Application and Libraries 

- Kubernates - manages work flows and services and Containered solution - every 3 months release 

- Cluster - PODS - Containers 

- Using Services user can communicate 

- Kubernates Architecture - kubectl - 

 - Master - kubectl connects API Server to get details 
 
   - API Server
   
   - etcd - database 
   
   - scheduler - pods scheduling 
   
   - container manager - Main - even API Server connects this to get info worker nodes  
 
 - Worker Nodes 
 
   - kubelet 
   
   - proxy 

   - container engine 
   
Kubernates vs docker 

	- Scaling 

	- Deployment - Zero time down 

Docker Commands : 
    - Containers - Combination of Application and Dependencies, kernal not included, virtually can run on any platform - converted to Images 

    - namespaces - 


 * docker info | less 
*  docker version 
*  docker search <searchname>
*  docker pull or docker run <imageName> echo Hello -> pull the images and prints hello 
*  docker push 
*  docker ps -> running container shows the list 
*  docker ps -a -> show images 
*  docker images -> displays list of images 
*  docker run -it <imagename> /bin/bash
*  docker rmi <imagename> - removes the image 
*  docker run --help -> gives details of this command
*  docker attach <imageName> -> will go inside the image 
*  docker start <imageName> -> starts the Image as container
*  docker top <imageName> -> Display PID information 
*  docker cp <source> <destination> ->copy file from docker image to destination
*  docker kill <imageName> -> kills containers 
*  docker save --> save image into the disk and gets converted to .tar file 
*  docker load --> loads .tar file and converts to image 
*  docker commit --> running container changes in the images
*  docker pause -> will not use the resources 
*  docker umpause -> starts using the resources 
*  docker rm -> removes the container 
*  docker start -> container starts 
*  docker stop -> stops the container 
*  docker kill -> container will be killed 
*  docker inspect -> docker info like IPAddress 
*  dockerfile -> docker build -t <name> .
 
 Two Types to install Kubernates : 
 
 a. minikube - virtual box 
    - master and nodes can be installed in the same machine
 
 b. kubeidm 
	- master and nodes can be installed in the different machine 
	
minikube - 
    minikube start 	
	kubectl will be installed 
	
	kubectl get nodes -> gives details about the nodes 
    minikube dashboard -> Graphical User Interface -> we can work on UI or cmd also 


    kubectl create -f <yamlfile>
	kubectl delete -f <yamlfile>
	
	kubectl get <resources> -o yaml  > myfile.yaml -> yaml details will be transfered to myFile.yaml
	
	kubectl api-resources 
	kubectl api-version
	kubectl explain pod -> gives all details 
	
	kubectl get deployment 
	kubectl get deployment/<application-name> -o yaml > myreousrces.yaml
	
	resources -> to define pods, deployment and resources
	
	pod -> contains container - > kubectl run nginx image =ngixn
	
	Replicas - creates copy
	
	recreate and rollout 
	recreate - downtime will be there 
	rollout - no downtime 
	
	kubectl get all 
	
	kubectl create -f <filename>
	kubectl get deployment.apps/reddis
	if there is change in yaml
	kubectl apply -f <filename>
	kubectl get pods 
	kubectl get deployment(resourcename)
	kubectl rollout deployment/reddis
	
	kubectl namespace -> one pod will not be visible to other pods 
	
	kubens -> to switch between namespaces 
	
	kubectl exec -it <podname> -c <containername>
	
	Services - every pod has kubeproxy and IPTABLES -> services act like loadbalances 
	
	Types of Services : 
	
	a. NodepOrt 
	
	b. Cluster IP - default
	
	c. LoadBalancer 
	 
	
 Difference between ReadinessProbe and Liveliness Probe : 

https://medium.com/@AADota/kubernetes-liveness-and-readiness-probes-difference-1b659c369e17

Kubernates Basics

https://medium.com/swlh/kubernetes-in-a-nutshell-tutorial-for-beginners-caa442dfd6c0

