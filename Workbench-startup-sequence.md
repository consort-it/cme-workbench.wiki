## Client side startup actions

When you first start the Angular client it queries some information which is then put in the local storage of the browser:

- User pool settings (for AWS cognito)
- Local environment (protocol and host)
- Dev environment (protocol and host)
- Prod environment (protocol and host)

The workbench then queries the "tooling"-namespace of each Kubernetes environment for running workbench services.

![sequence](https://github.com/consort-it/cme-workbench/blob/master/img/github-startup-sequence.PNG)

This sequence is necessary because the microservices for CME Workbench use a security-in-depth approach and can't be accessed without valid JWT token:

## Credentials for the Microservice kubernetes-adapter

None of the tooling microservices ("adapters") can be accessed without autentication/authorization. These credentials are transported via a JWT issued by AWS Cognito. The microservice checks for each REST request from a client if the current user is authorized to perform the action.

When a action it authorized for the user the microservice uses a technical identity to access Kubernetes via the API using the Kubernetes master node:

## Credentials for Kubernetes API

You might have noticed that the UI only requires the URLs for the Kubernetes environment. The credentials for those environments are configured with the microservices and can't been modified/viewed in the workbench! 







