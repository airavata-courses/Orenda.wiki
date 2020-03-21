 ### Task Summary for Milestone 2

* Containerized each service using docker.
* Created a Kubernetes cluster with a master node and two worker nodes(VMs created on JetStream). 
* Deployed micro-services on worker pods using deployment files.
* Built the CI/CD pipeline using TravisCI
* On every successful TravisCI build, TravisCI connects to the master node of the kubernetes cluster via ssh with encrypted key and updates the associated pod by running the shell file at the corresponding node.

### Commits can be made to the following branches to test the CI/CD pipeline:
* [deployAnalysis](https://github.com/airavata-courses/Orenda/tree/deployAnalysis)
* [deployApi](https://github.com/airavata-courses/Orenda/tree/deployApi)
* [deployFrontend](https://github.com/airavata-courses/Orenda/tree/deployFrontend)
* [deployKafka](https://github.com/airavata-courses/Orenda/tree/deployKafka)
* [deployModelling](https://github.com/airavata-courses/Orenda/tree/deployModelling)
* [deployRetrieval](https://github.com/airavata-courses/Orenda/tree/deployRetrieval)
* [deploySession](https://github.com/airavata-courses/Orenda/tree/deploySession)
* [deployUser](https://github.com/airavata-courses/Orenda/tree/deployUser)

### Run the application on VM Kubernetes cluster

  #### Requirements

  - Kubernetes cluster set up on the VMs in jetstream

 
  #### Steps to set up VM Cluster
  
  We have setup one master node and 2 worker nodes of kubernetes across three VMs .
  
We followed this [https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-18-04](https://www.digitalocean.com/community/tutorials/how-to-create-a-kubernetes-cluster-using-kubeadm-on-ubuntu-18-04) guide to setup the cluster.

We have our master and worker nodes on the following IPs:
* Master node: 149.165.170.101
* Worker 1: 149.165.170.249 
* Worker 2: 149.165.169.39

##Graph results