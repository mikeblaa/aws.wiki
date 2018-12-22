https://aws.amazon.com/getting-started/projects/deploy-kubernetes-app-amazon-eks/

Date Worked: 12/22/2018

# Notes

## Create your Amazon EKS Cluster VPC

|                |                      |
|----------------|----------------------|
|SecurityGroups: | sg-043d4a4b150fc2858 |
|VpcId:          | vpc-079de9aac65deeef9 |
|SubnetIds:      | subnet-05eaa8b6fad245164,subnet-07e85321fa2762246,subnet-0876768cd41416f53 |

## Step 1: Create Your Amazon EKS Cluster

Cluster name: kube-cluster

## Step 3: Launch and Configure Amazon EKS Worker Nodes

|                  |                           |
|------------------|---------------------------|
|Stack name:       | kube-cluster-worker-nodes |
|NodeGroupName:    | kube-cluster-worker-nodes-node-group |
|NodeImageId:      | ami-053cbe66e0033ebcf |
|NodeInstanceRole: | arn:aws:iam::155016566802:role/kube-cluster-worker-nodes-NodeInstanceRole-1UKJ3MCV93OY5 |

## Results
![](https://github.com/mikeblaa/aws/blob/master/images/Screenshot%20from%202018-12-22%2015-26-55.png)
