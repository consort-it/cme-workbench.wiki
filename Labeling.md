Attaching **labels on resources** is one of the core principles for any cloud or container orchestration. It is the technical enabler to filter raw data for reports.

Labels are key/value pairs which can be applied to:
- Docker images
- Kubernetes resources
- AWS cloud resources
- Jira tasks
- ...

The core problem is that all those tools/applications are independent and key/value pairs are managed/applied in different technical sources. If labels don't match it isn't recognized until some kind of reporting fails or returns incomplete data.

Quite a lot of functionality of the CME Workbench is built upon labels.