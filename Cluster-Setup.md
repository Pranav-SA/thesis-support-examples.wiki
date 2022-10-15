## Setup your testing cluster

*Following guidelines are only for reference purposes and are derived from the author's trial and usage. There exist much simpler ways to achieve the same*

**Note:** These are general guidelines for the purpose of setup on mentioned providers which do not consider restrictive production environments. Also, the **AWS Devscratch** environment specific to Concur can also be found below.
<br>
Since we require Kubernetes, we will need kubectl as well as a Kubernetes cluster. The cluster can be:

<br> Do not run script without inspection


- [Docker Desktop](../blob/main/experiments-setup/cluster-setup-multiprovider/docker.sh)
- [Minikube](../blob/main/experiments-setup/cluster-setup-multiprovider/minikube.sh)
- [K3d](../blob/main/experiments-setup/cluster-setup-multiprovider/k3d.sh) (personal favourite for local - supports multinode)
- [GKE](../blob/main/experiments-setup/cluster-setup-multiprovider/gke.sh)
- [EKS](../blob/main/experiments-setup/cluster-setup-multiprovider/eks.sh) (preferred choice since - Concur is AWS Native)
- [AKS]((../blob/main/experiments-setup/cluster-setup-multiprovider/aks.sh))

<br>Minikube and Docker Desktop is single-node clusters, with both the worker node and the control plane mixed together. Thus, node-level experiments are not applicable here<br>
Other than Kubectl, install Helm v3, Python v3, and pip. <br>
<br>

Also, for high availability and scalability use: [multi-region and scalable cluster](../tree/main/experiments-setup/cluster-setup-multiprovider/) `*.-regional-scalable.sh`.

### AWS Devscratch
Some things to keep in mind for setting up your experiment environment. (Confirm as per your requirement - derived from observation)
<br><br>

1- After cluster setup, it may be required to add kubectl/eksctl user to the identitymapping. I used `	eksctlcreateiamidentitymapping--cluster<cluster-name>--arnarn:aws:iam::<id>:user/<user-name>--groupsystem:masters--usernameops-user` <br>

2- Check security groups: there must be an inbound rule for ssh into the instance and an outbound rule for kubelet from instance to communicate for joining nodegroup.<br>

3- Make use of [template](../blob/main/cluster-setup-multiprovider/devscratch_template.txt) for launching instances and as a base for other actions. This already logs into ECR for your instance boot which is already in the VPC.