Because we need some hooks for the CD pipeline we need a well defined setup which is a combination of AWS resources and Kubernetes components:
- Load balancing / SSL termination
- Ingress controller setup
- Host headers / namespaces

![setup](https://github.com/consort-it/cme-workbench/blob/master/img/github-k8s-config.PNG)