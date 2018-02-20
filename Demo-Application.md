[[CME Workbench]]

# Timesheet use case

The **timesheet app** features a demo use case from IT. Several consultants work on different projects and use the app to report the activity to their managers.

This is a sample list of activities for the consultant Nico König for a day:

![Screen1](https://github.com/consort-it/cme-workbench/blob/master/img/tracking-1.PNG)

This is the dialog to add or edit an acivity:

![Screen2](https://github.com/consort-it/cme-workbench/blob/master/img/tracking-2.PNG)

The demo app doesn't feature complex business logic - it is all about the plumbing.

# Showcased elements & practices

The timesheet app illustrates elements which are required by most of the typical business applications:
- Authentication (login with AWS Cognito)
- Authorization (different roles via JWT scopes)
- NoSQL data base (using managed AWS PostgresSQL)
- Mobile first design (using Material Design user interface components)
- Composing a "dumb" UI with REST microservices
- Using cloud services (like S3, SQS, SNS) in microservices

# Technical compontents
The demo application is composed of several components to create a **timesheet app** (an angular app with some backend services and authentication):

Component | Description | Docker-Container
----------|-------------|------------------
[Timesheet UI](https://github.com/consort-it/timesheet-ui) | An Angular 5 app to enter and query data | [Artifactory](https://jfrog.io)
[Timesheet backend](https://github.com/consort-it/timesheet-backend)  | A Java 8/Spark microservice which stores data in a AWS RDS PostgresSQL DB | [Artifactory](https://jfrog.io)
[Excel exporter](https://github.com/consort-it/excel-exporter)  | A message driven microservice which sends exported data via eMail | [Artifactory](https://jfrog.io)
[Synthetic test](https://github.com/consort-it/timesheet-synth-test)  | A Cucumber powered containerized integration test which is meant to be run continuously to monitor core processes of the timesheet app | [Artifactory](https://jfrog.io)