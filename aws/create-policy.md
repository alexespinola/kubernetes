aws iam create-policy \
    --policy-name AWSLoadBalancerControllerIAMPolicy \
    --policy-document file://iam_policy.json


DOCUMENTATION:

https://docs.aws.amazon.com/es_es/eks/latest/userguide/associate-service-account-role.html