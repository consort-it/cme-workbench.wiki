Our base setup is deployed to Kubernetes. This means any Docker container/microservice has to be Kubernetes compliant. While this compliance might sound "product specific" it just means that the microservices are build according to the [12 factor app rules](https://dzone.com/articles/the-12-factor-app-a-java-developers-perspective):

# Endpoints
The service usually exposes endpoints on different ports:
- 80: REST API for clients
- 81: Tooling/Actuator ports like /health used by Kubernetes cluster management

# Authorization
Any 'non public' method in a REST API has to be secured by JWTs which are expected in the Authorization http-header.

# Environment variables
Configuration is taken from env variables.

# Logging
The service needs to log to STDOUT and STDERR.