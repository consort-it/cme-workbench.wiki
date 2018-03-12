For our Timesheet App we needed some authentication mechanism.
This is the reason why we chose AWS Cognito:

> Amazon Cognito makes it easy for you to have users sign up and sign in to your apps, federate identities from social identity providers, secure access to AWS resources and synchronize data across multiple devices, platforms, and applications.

This tutorial is split into 2 parts:
1. How to create a user pool and users
2. How to connect your app to Cognito

## 1. How to create a user pool
* Log into your AWS console
* Go to Cognito
* Click on "Create a user pool"
* Type in a pool name and click on "Review defaults"
* Review the settings and click on "Create pool"
* Now click on "Users and groups"
* You can add a user

## 2. How to connect your app to Cognito
* Install the npm or yarn package aws-amplify
* Add ui elements for your user login to your app
* Connect your login ui to AWS Cognito following the instructions instructions on the [aws-amplify github page](https://github.com/aws/aws-amplify)