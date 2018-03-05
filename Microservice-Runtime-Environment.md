--- 
Work in Progress



## Highlevel View:
Gängige Praxis ist es ... Microservices do not run a normal program on your computer - instead they run as a Docker-Container within a Node on a Kubernetes Cluster which is either simulated via Minikube on your computer or runs on AWS.

## Prerequisites:
you will need Virtualbox and Vagrant

## Detailed Explanation
So in order to Dockerize your eg.Java-Application or Python-Application we need Docker.
Docker normally runs in a Linux environment.
So even if you are running Windows you will have to present Docker some kind of Linux-Base.

Possibility 1: You have Linux or OSX on your machine:


Possibility 2: You have Windows on your machine:
Although there is a Docker-Version for Windows this version will not help us very much as it will only run windows-dockerimages. As we want to run docker-images that run on a Linux-Docker we also need a Linux-Base.
This becomes possible with .

First install vagrant on your machine. You can get it here. 
To use vagrant you will have to check out https://gitlab.consort-it.de/cme/vagrant-lifecycle .

To run Kubernetes locally on your machine you will have to install Minikube.


build.sh
weil docker auf Linuxkisten...
build.sh baut unter angabe des imagenamens, der registry und der Version ein Dockerimage...
Ziel des Skriptes ist das Docker image zu bauen, zu taggen und gegen ein repository zu pushen