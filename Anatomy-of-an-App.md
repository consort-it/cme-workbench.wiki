The timesheet demo app illustrates the minimal set of components for a typical **microservice app**:

* Angular REST Client (static HTML in S3)
* Backend microservice (for data persistence)
* Worker service (for async data import/export)
* Synthetic test (containerized integration test)

![Demo app](https://github.com/consort-it/cme-workbench/blob/master/img/github-demo-app.PNG)

Because anything can fail any time (not only but also in a cloud environment) a synthetic test is part of the application. The synthtic test is periodically run to test the essential workflows of the application and relevant cloud services.