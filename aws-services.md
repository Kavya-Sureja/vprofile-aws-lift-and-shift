AWS Services and Concepts

1. Amazon EC2 (Elastic Compute Cloud)

Amazon EC2 provides virtual servers in the AWS Cloud.

In this project, EC2 instances were used to host the different components of the VProfile application.

Four initial instances were created:

- "vprofile-app01" – Ubuntu server running Apache Tomcat.
- "vprofile-db01" – Amazon Linux 2023 server running MySQL.
- "vprofile-mc01" – Amazon Linux 2023 server running Memcached.
- "vprofile-rmq01" – Amazon Linux 2023 server running RabbitMQ.

Additional application instances could be launched through Auto Scaling.

2. Amazon Machine Image (AMI)

An AMI is a template used to launch EC2 instances with a predefined operating system and configuration.

In this project, an AMI was created from the application server as part of the application scaling setup.

3. EC2 Launch Template

A Launch Template stores the configuration required to launch EC2 instances.

It can include:

- AMI selection
- Instance type
- Key pair
- Security groups
- Storage configuration

The Launch Template was used as the configuration source for the Auto Scaling Group.

4. EC2 Auto Scaling

Auto Scaling helps maintain application capacity by automatically launching or terminating EC2 instances based on configured scaling requirements.

In this project, an Auto Scaling Group was configured using the application server's Launch Template.

New application instances could be registered with the Target Group to serve incoming traffic.

5. Elastic Load Balancing – Application Load Balancer (ALB)

An Application Load Balancer distributes incoming application traffic across registered targets.

In this project:

- The ALB received incoming HTTP requests.
- The listener used HTTP on port 80.
- Traffic was forwarded to the Target Group.
- Application instances received traffic on port 8080.

The ALB provided a single AWS-generated DNS endpoint for accessing the application.

6. Target Group

A Target Group is a collection of registered targets that receive traffic from a load balancer.

In this project, the Target Group contained the application EC2 instance or instances.

- Target port: 8080
- Health checks were configured to monitor application availability.
- The ALB forwarded requests to healthy registered targets.

7. Amazon Route 53

Amazon Route 53 is an AWS DNS (Domain Name System) service.

In this project, a Private Hosted Zone was used for internal DNS resolution.

Internal DNS records were configured for:

- "db01" – Database server
- "mc01" – Memcached server
- "rmq01" – RabbitMQ server

This allowed the application server to communicate with backend services using internal DNS names rather than depending directly on private IP addresses.

No custom domain was purchased. The application was accessed using the AWS-generated ALB DNS name.

8. Amazon S3 (Simple Storage Service)

Amazon S3 is an object storage service used to store and retrieve files.

In this project, S3 was used to store the Maven-built VProfile WAR (Web Application Archive) artifact.

The deployment process involved:

1. Building the application using Maven.
2. Uploading the WAR artifact to an S3 bucket.
3. Transferring the artifact from S3 to the application EC2 instance using AWS CLI.
4. Deploying the artifact on Apache Tomcat.

9. AWS Identity and Access Management (IAM)

IAM manages access to AWS services and resources through users, roles and policies.

In this project, IAM permissions were configured to provide the required S3 access for the deployment workflow.

This enabled the required interaction with the S3 bucket.

10. AWS Command Line Interface (AWS CLI)

AWS CLI allows users to interact with AWS services through terminal commands.

In this project, AWS CLI was used to transfer the application artifact from the S3 bucket to the EC2 application server.

11. AWS CloudShell

AWS CloudShell is a browser-based shell that provides command-line access to AWS services.

It was used during the project to execute AWS-related commands without requiring a separately configured local command-line environment for those operations.

12. Amazon CloudWatch

Amazon CloudWatch is an AWS monitoring and observability service.

In this project, CloudWatch was used to monitor EC2 CPU utilization.

A CPU utilization alarm was configured, and a stress test was performed on the application server to generate CPU load and verify the alarm behavior.

13. Amazon EBS (Elastic Block Store)

Amazon EBS provides persistent block storage volumes for EC2 instances.

EBS volumes can store operating system files, application files and other instance data.

EBS was covered as part of the AWS storage concepts studied during this project.

14. EBS Snapshots

EBS snapshots are point-in-time backups of EBS volumes.

They are stored in AWS-managed infrastructure and can be used to restore data or create new EBS volumes.

Snapshots were covered as part of the storage concepts studied.

15. Amazon EFS (Elastic File System)

Amazon EFS is a scalable shared file storage service that can be accessed by multiple Linux-based EC2 instances.

It is useful when multiple application servers need access to shared files.

EFS was covered as an AWS storage concept. It was not configured as a mounted shared filesystem in this project.

16. Summary

This project provided practical experience with AWS infrastructure, application deployment, load balancing, scaling and monitoring.

The main services used in the deployment workflow included:

- Amazon EC2
- Amazon S3
- AWS IAM
- AWS CLI
- AWS CloudShell
- Amazon Route 53
- Application Load Balancer
- Target Groups
- EC2 AMI and Launch Templates
- Auto Scaling Groups
- Amazon CloudWatch

Additional storage concepts covered included EBS, EBS snapshots and EFS.

Together, these services demonstrate how a multi-tier Java application can be deployed and managed on AWS using a Lift & Shift approach.
