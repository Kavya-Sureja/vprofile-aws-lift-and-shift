VProfile AWS Lift & Shift Deployment

1. Project Overview

This project demonstrates the deployment of the VProfile multi-tier Java web application on Amazon Web Services (AWS) using a Lift & Shift approach.

The existing application architecture was deployed on AWS EC2 instances, with separate instances for the application server and backend services. AWS services were used to configure internal communication, application deployment, load balancing, scaling and monitoring.

The project focuses on understanding how an existing multi-tier application can be migrated to cloud infrastructure and managed using AWS services.

1.1 Project Objectives

- Set up AWS infrastructure for a multi-tier Java application.
- Configure EC2 instances for application and backend services.
- Establish secure communication between application tiers.
- Configure internal DNS using Amazon Route 53.
- Build and deploy the application using Apache Maven.
- Store and transfer application artifacts using Amazon S3 and AWS CLI.
- Configure an Application Load Balancer and Target Group.
- Understand application scaling using AMI, Launch Template and Auto Scaling Group.
- Monitor EC2 resources and configure CloudWatch alarms.

2. AWS Infrastructure Setup

Four initial EC2 instances were created to host the application and its backend services.

2.1 EC2 Instance Details

2.1.1 Application Server

- Instance Name: "vprofile-app01"
- Operating System: Ubuntu
- Instance Type: t2.micro
- Application Service: Apache Tomcat
- Purpose: Hosts the VProfile Java web application.

2.1.2 Database Server

- Instance Name: "vprofile-db01"
- Operating System: Amazon Linux 2023
- Instance Type: t2.micro
- Database Service: MySQL
- Purpose: Stores application data.

2.1.3 Caching Server

- Instance Name: "vprofile-mc01"
- Operating System: Amazon Linux 2023
- Instance Type: t2.micro
- Service: Memcached
- Purpose: Provides caching for the application.

2.1.4 Message Broker Server

- Instance Name: "vprofile-rmq01"
- Operating System: Amazon Linux 2023
- Instance Type: t2.micro
- Service: RabbitMQ
- Purpose: Handles application messaging.

2.2 EC2 Key Pair Configuration

A key pair named "vprofile-prod-key" was created using the RSA key pair type.

The private key was downloaded and used for secure SSH access to the EC2 instances.

3. Security Group Configuration

Three security groups were configured to control inbound traffic between the load balancer, application server and backend services.

3.1 vprofile-ELB-SG

Purpose: Controls incoming traffic to the Application Load Balancer.

Inbound Rules:

- HTTP — TCP 80 — Source: Anywhere IPv4 ("0.0.0.0/0")
- HTTP — TCP 80 — Source: Anywhere IPv6 ("::/0")
- HTTPS — TCP 443 — Source: Anywhere IPv4 ("0.0.0.0/0")
- HTTPS — TCP 443 — Source: Anywhere IPv6 ("::/0")

3.2 vprofile-app-sg

Purpose: Controls access to the application EC2 instance.

Inbound Rules:

- Custom TCP — Port 8080 — Source: "vprofile-ELB-SG"
- SSH — TCP 22 — Source: My IP

3.3 vprofile-backend-sg

Purpose: Controls access to backend services from the application tier.

Inbound Rules:

- MySQL — TCP 3306 — Source: "vprofile-app-sg"
- Memcached — TCP 11211 — Source: "vprofile-app-sg"
- RabbitMQ — TCP 5672 — Source: "vprofile-app-sg"
- SSH — TCP 22 — Source: My IP

3.4 Security Group Communication Flow

Internet → Application Load Balancer → Application EC2 → Backend Services

The HTTPS port 443 rules were present in the load balancer security group, but this deployment used an HTTP listener. No HTTPS listener or SSL certificate was configured.

4. Internal DNS Configuration

4.1 Route 53 Private Hosted Zone

Amazon Route 53 was used to create a Private Hosted Zone for internal service name resolution.

4.2 Backend DNS Records

DNS records were configured for the backend instances:

- "db01" — Resolves to the private IP of the MySQL instance.
- "mc01" — Resolves to the private IP of the Memcached instance.
- "rmq01" — Resolves to the private IP of the RabbitMQ instance.

This allowed the application server to communicate with backend services using internal DNS names instead of relying directly on private IP addresses.

5. Application Build and Deployment

5.1 Application Build Using Maven

The VProfile Java application was prepared and built using Apache Maven.

The generated WAR (Web Application Archive) file was used to deploy the application on the Apache Tomcat server.

5.2 Deployment Workflow

1. Prepare the VProfile application and its configuration.
2. Build the application using Apache Maven.
3. Generate the WAR deployment artifact.
4. Upload the WAR file to Amazon S3.
5. Use AWS CLI to transfer the WAR file from S3 to the application EC2 instance.
6. Stop the Tomcat service before deployment.
7. Place the WAR file in the Tomcat deployment directory.
8. Restart Tomcat and verify the application deployment.

6. Amazon S3, IAM and AWS CLI

6.1 Amazon S3

Amazon S3 was used to store the application WAR artifact before transferring it to the application server.

6.2 AWS IAM

IAM access was configured to allow the required operations with Amazon S3.

6.3 AWS CLI and CloudShell

- AWS CLI was used to interact with AWS services and transfer the WAR artifact from S3 to the EC2 instance.
- AWS CloudShell was used to work with AWS command-line operations.

7. Application Load Balancer

7.1 ALB Configuration

An Application Load Balancer (ALB) was configured to distribute incoming application requests.

The configuration included:

- Creating an Application Load Balancer.
- Creating a Target Group.
- Configuring the Target Group to use port 8080.
- Registering application instances as targets.
- Configuring an HTTP listener on port 80.
- Forwarding incoming requests to the Target Group.
- Using health checks to monitor target availability.

7.2 Application Access

The application was accessed using the AWS-generated DNS name of the load balancer.

No custom domain was purchased or configured.

8. AMI, Launch Template and Auto Scaling Group

8.1 Amazon Machine Image (AMI)

After configuring the application EC2 instance, an Amazon Machine Image (AMI) was created from the configured application server.

8.2 Launch Template

The AMI was then used to create a Launch Template.

The Launch Template defines the configuration used to launch application instances.

8.3 Auto Scaling Group (ASG)

An Auto Scaling Group was configured using the Launch Template to understand how additional application instances can be launched when required.

8.4 Target Group Association

The Auto Scaling Group was associated with the Target Group so that instances launched by the group could participate in load balancing.

8.5 Purpose of Each Component

- AMI: Provides an image of the configured application instance.
- Launch Template: Defines the configuration used to launch application instances.
- Auto Scaling Group: Manages the number of application instances based on scaling requirements.
- Target Group: Routes load balancer traffic to registered application instances.

9. CloudWatch Monitoring and Alarm

9.1 CPU Utilization Monitoring

Amazon CloudWatch was used to monitor EC2 CPU utilization.

9.2 CloudWatch Alarm Configuration

A CPU utilization alarm was configured to understand AWS monitoring and alerting.

9.3 CPU Stress Test

A stress test was performed on an EC2 instance to increase CPU utilization and observe the alarm behaviour.

This exercise helped demonstrate how CloudWatch can monitor infrastructure resources and generate alerts when configured thresholds are reached.

10. AWS Storage Concepts

The following AWS storage services and concepts were also studied as part of the project.

10.1 Amazon EBS

Block storage used with EC2 instances.

10.2 EBS Snapshots

Point-in-time backups of EBS volumes.

10.3 Amazon S3

Object storage, used in this project to store the application WAR artifact.

10.4 Amazon EFS

Managed file storage that can be shared across multiple EC2 instances.

Note: S3 was used for application artifact storage. EBS, snapshots and EFS were covered as additional storage concepts; an EFS mount is not claimed as part of this deployment.

11. Technologies and AWS Services Used

11.1 Application and Build Technologies

- Java
- Apache Maven
- Apache Tomcat
- WAR deployment

11.2 Backend Services

- MySQL
- Memcached
- RabbitMQ

11.3 AWS Services

- Amazon EC2
- Amazon S3
- AWS IAM
- AWS CLI
- AWS CloudShell
- Amazon Route 53
- Application Load Balancer (ALB)
- Target Group
- Amazon Machine Image (AMI)
- Launch Template
- Auto Scaling Group (ASG)
- Amazon CloudWatch
- Amazon EBS
- EBS Snapshots
- Amazon EFS

12. Key Learnings

12.1 Infrastructure and Networking

- Launching and managing EC2 instances.
- Configuring security groups for controlled communication.
- Using Route 53 private DNS for internal service discovery.

12.2 Application Deployment

- Building Java applications using Apache Maven.
- Deploying WAR artifacts on Apache Tomcat.
- Using Amazon S3 and AWS CLI for artifact storage and transfer.

12.3 Load Balancing and Scaling

- Configuring an Application Load Balancer and Target Group.
- Creating AMIs and working with Launch Templates.
- Understanding application scaling using Auto Scaling Groups.

12.4 Monitoring and Storage

- Monitoring EC2 resources and configuring CloudWatch alarms.
- Understanding EBS, EBS Snapshots, S3 and EFS.

13. Project Outcome

Successfully set up the VProfile application infrastructure on AWS and worked through the application deployment process using EC2, S3, Route 53, an Application Load Balancer and other AWS services.

This project provided practical exposure to Lift & Shift migration, multi-tier application deployment, cloud infrastructure configuration, load balancing, scaling and monitoring.
