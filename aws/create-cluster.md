## Create an EKS Cluster without Node Groups
You can create an EKS cluster without any node groups using the following `eksctl` command:


eksctl create cluster \
--name test-cluster \
--region eu-west-2 \
--zones eu-west-2a,eu-west-2b \
--without-nodegroup
