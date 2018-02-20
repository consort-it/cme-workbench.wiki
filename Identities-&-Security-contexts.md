# Identities

It is important to understand that there are two types of identities in the CME Workbench context: the **frontend identity** (e. g. a DevOps engineer) which uses the CME Workbench UI and logs in via an user pool in AWS Cognito.
The UI uses REST calls against a microservice to interact with backend systems (e. g. a PostgresSQL database). To access the database a **technical identity** is required.

![Security overview](https://github.com/consort-it/cme-workbench/blob/master/img/github-security-2.PNG)

# Security contexts

One security context is managed by AWS Cognito (the user base) and the other one by Hashicorp Vault (the credentials base).