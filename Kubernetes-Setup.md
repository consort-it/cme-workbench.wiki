Because we need some hooks for the CD pipeline we need a well defined setup which is a mash up of AWS resources and Kubernetes components:
- Load balancing / SSL termination
- Ingress controller setup
- Host headers / namespaces

The following figure shows **our demo Kubernetes environment** on AWS:

![setup](https://github.com/consort-it/cme-workbench/blob/master/img/github-k8s-config.PNG)

## Dev and prod environments

To have some kind of half-way realistic setup we will use two namespaces in Kubernetes to simulate a development environment (dev) and production environment (prod).

Please note that this is just **demo setup** for the CME Workbench - in the real world you can build the same setup in many ways, like completely separate Kubernetes clusters for dev and prod.

## Usage of host headers

Our setup implies that two namespaces in kubernetes form enviornments: dev and prod. Those environments need different host names in Route 53 which are mapped to the same ELB.

Do not forget to add those hosts (=routing information) to the ingress resources later on:
```
apiVersion: extensions/v1beta1
kind: Ingress
metadata:
  name: sample-ingress-nginx
  annotations:
    kubernetes.io/ingress.class: "nginx"
    ingress.kubernetes.io/rewrite-target: /
spec:
  rules:
  - host: devhost.com
    http:
      paths:
      - path: /tasks
```
This name based virtual hosting is the reason why we can expose different paths for dev and prod system.

## Installing nginx as ingress controller

Per default there is no ingress controller installed with most Kubernetes setups. For ingress resources (=partial configurations of the nginx reverse proxy section) to work at all it is necessary to install a nginx ingress controller.

See also the explanations at [Installing nginx ingress controller](http://rahmonov.me/posts/nginx-ingress-controller/).

## Configuring ELB as k8s service
Kubernetes needs to know about the external AWS load balancer. This is done by defining a service and annotating the SSL termination ("backend communication via https"):
```
apiVersion: v1  
kind: Service  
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

## Exposing nginx as endpoint to the ELB

One of the crucial points in the call chain is how the ingress controller can be contacted by the ELB: After the protocol was switched from https: to http on the load balancer the host is replaced and the original request host is added as http header by the ELB (along with some other forwarding information).

Nginx is a [simple fanout](https://kubernetes.io/docs/concepts/services-networking/ingress/#simple-fanout) for all services in the cluster.

