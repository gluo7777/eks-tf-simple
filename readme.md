https://developer.hashicorp.com/terraform/tutorials/kubernetes/eks

https://docs.aws.amazon.com/eks/latest/userguide/what-is-eks.html
![alt text](image.png)

```
aws eks list-clusters
aws eks update-kubeconfig --region us-east-1 --name eks-tf-simple
kubectl version
kubectl get all
aws eks describe-nodegroup \
  --cluster-name eks-tf-simple \
  --nodegroup-name simple-node-group-1 \
  --query "nodegroup.{Status:status,Health:health}" \
  --output json
```