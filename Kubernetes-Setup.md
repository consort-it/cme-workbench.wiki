Because we need some hooks for the CD pipeline we need a well defined setup which is a combination of AWS resources and Kubernetes components:
- Load balancing / SSL termination
- Ingress controller setup
- Host headers / namespaces

![setup](https://github.com/consort-it/cme-workbench/blob/master/img/github-k8s-config.PNG)

## Installing nginx as ingress controller

Per default there is no ingress controller installed with most Kubernetes setups. For ingress resources (=partial configurations of the nginx reverse proxy section) to work at all it is necessary to install a nginx ingress controller.

See also the explanations at [Installing nginx ingress controller](http://rahmonov.me/posts/nginx-ingress-controller/).

## Configuring ELB as k8s service
Kubernetes needs to know about the external AWS load balancer. This is done by defining a service and annotating the SSL termination ("backend communication via https"):
```
kind: Service  
apiVersion: v1  
metadata:  
  name: aws-elb-service
  namespace: nginx
  annotations:
    service.beta.kubernetes.io/aws-load-balancer-ssl-ports: "443"
    service.beta.kubernetes.io/aws-load-balancer-ssl-cert: "arn:aws:acm:us-west-2:accountNumber:certificate/certificateName"
    service.beta.kubernetes.io/aws-load-balancer-backend-protocol: "http"
spec:  
  selector:
    deployment: aws-elb-service
  ports:
    - name: http
      protocol: TCP
      port: 80
      targetPort: 80
    - name: https
      protocol: TCP
      port: 443
      targetPort: 80
  type: LoadBalancer
```