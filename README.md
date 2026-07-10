# AWS Three Tier Web Architecture Workshop

## Description:

This project is part of Manar AWS Solution Architect Associate Program. it is a hands-on of architecting and deploying a three-tier web architecture in AWS. We will be manually creating the necessary network, security, app, and database components and configurations in order to run this architecture in an available and scalable manner.

## Pre-requisites:

1. An AWS account.
1. IDE or text editor of your choice.
1. Application code.

## Architecture Overview

![Architecture Diagram](./application-code/web-tier/src/assets/3TierArch.png)

In this architecture, a public-facing Application Load Balancer forwards client traffic to our web tier EC2 instances runningin auto scaling group. a rule listner to forward api traffic to the application tier instance in second autoscaling group. The web tier is configured to serve a React.js website. API calls to the application tier is served by Node.js application. The application tier manipulates data in an AWS RDS for MySQL multi-AZ database (used single instance due to free account limitations) and returns it to our web tier. Load balancing, health checks and autoscaling groups are created at each layer to maintain the availability of this architecture.

AWS SSM fleet manager is used to manage ec2 instances in the account and for creating AMI images for the ASG templates.

Network Security Groups are used to control and secure traffic between different layers.

`web tier is running on port 80 && app tier running on port 4000 && database port 3306 `

## Project Instructions:

Live Deployment URL [here](http://project.coral.qd.je/)

screenshots in assets directory.

Source [AWS Three Tier Web Architecture](https://catalog.us-east-1.prod.workshops.aws/workshops/85cd2bb2-7f79-4e96-bdee-8078e469752a/en-US)
