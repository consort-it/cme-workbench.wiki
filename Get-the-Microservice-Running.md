

### 1. Pull Git repo
You wrote your service and put it to a git-repo.
Now it's time to 

### 2. Build Docker image
Your service should contain a build.sh which executes the build of the docker image which is needed in order for the service being deployed. Besides the docker build command the build.sh retrieves information where to store the resulting image and how it is named and versioned.

### 3. Get Kubenetes running
Either install and start minikube on your local machine or deploy Kubernetes into the cloud of your choice - for example on AWS.

### 4. Run Service in Kubernetes
By running `kubectl run image` your image gets deployed.

### 5. Expose Ports
Your service still has to be exposed to be reachable from outside.
You can do this by using `kubectl expose service`.
