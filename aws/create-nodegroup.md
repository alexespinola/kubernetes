eksctl create nodegroup \
  --cluster test-cluster \
  --region eu-west-2 \
  --name test-worker \
  --node-ami-family Ubuntu2404 \
  --node-type t4g.small \
  --nodes 1 \
  --nodes-min 1 \
  --nodes-max 3 \
  --asg-access