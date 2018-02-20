Our base setup is deployed to Kubernetes. This means any Docker container/microservice has to be Kubernetes compliant. While this compliance might sound "product specific" it just means that the microservices are build according to the [12 factor app rules](https://dzone.com/articles/the-12-factor-app-a-java-developers-perspective):

![overview](https://github.com/consort-it/cme-workbench/blob/master/img/github-microservice.PNG)

# Endpoints
The service usually exposes endpoints on different ports:
- 8080: REST API for clients
- 8081: Tooling/Actuator ports like /health used by Kubernetes cluster management

# Authorization
Any 'non public' method in a REST API has to be secured by JWTs which are expected in the Authorization http-header.

For details see [Identities &amp; Security contexts](https://github.com/consort-it/cme-workbench/wiki/Identities-&-Security-contexts).

**Because AWS Cognito generates the JWT token the microservices are AWS specific.**

# Service to Service communication
Asynchronous communication requires some message broker (which is in many cases RabbitMQ). Our CME services use AWS SQS.

**Because AWS SQS delivers messages the microservices are AWS specific**

# Environment variables
Configuration is taken from env variables.

# Logging
The service needs to log to STDOUT and STDERR.