AWS Architecture – VProfile Lift & Shift

1. Architecture Overview

This project demonstrates the deployment of the VProfile multi-tier Java application on Amazon Web Services (AWS) using a Lift & Shift approach.

The application infrastructure is hosted on Amazon EC2 instances, with separate instances for the application server, database, caching and message broker services.

An Application Load Balancer (ALB) handles incoming application traffic, while AWS services support internal DNS resolution, application deployment, scaling and monitoring.

2. Architecture Components

2.1 Application Server

- EC2 instance: "vprofile-app01"
- Operating System: Ubuntu
- Application Server: Apache Tomcat
- Application traffic is received through the Application Load Balancer on port 8080.

2.2 Database Server

- EC2 instance: "vprofile-db01"
- Operating System: Amazon Linux 2023
- Database: MySQL
- Port: 3306

2.3 Caching Server

- EC2 instance: "vprofile-mc01"
- Operating System: Amazon Linux 2023
- Service: Memcached
- Port: 11211

2.4 Message Broker Server

- EC2 instance: "vprofile-rmq01"
- Operating System: Amazon Linux 2023
- Service: RabbitMQ
- Port: 5672

2.5 Load Balancing

- Application Load Balancer receives incoming HTTP traffic.
- Target Group forwards traffic to the application instances on port 8080.
- Health checks are configured to monitor target availability.

2.6 Internal DNS

- Amazon Route 53 Private Hosted Zone is used for internal DNS resolution.
- DNS records are configured for the database, Memcached and RabbitMQ servers.

3. Application Request Flow

1. Users access the application using the Application Load Balancer DNS name.
2. The ALB receives HTTP traffic on port 80.
3. The ALB forwards requests to the configured Target Group.
4. The Target Group routes requests to the Tomcat application instance on port 8080.
5. The application communicates with MySQL, Memcached and RabbitMQ using internal DNS records.
6. The application response is returned through the load balancer.

4. Application Deployment Architecture

The application deployment process follows these steps:

1. The VProfile Java application is prepared for deployment.
2. Maven is used to build the application and generate a WAR package.
3. The WAR artifact is uploaded to an Amazon S3 bucket.
4. AWS CLI is used to transfer the artifact from S3 to the application EC2 instance.
5. The Tomcat service is stopped before deployment.
6. The WAR file is deployed to the Tomcat application directory.
7. Tomcat is restarted and the application is verified.
8. The application is accessed through the ALB DNS name.

5. Application Scaling Architecture

The project also covers application instance scaling using AWS services.

1. An Amazon Machine Image (AMI) is created from the configured application EC2 instance.
2. A Launch Template is created using the required instance configuration.
3. An Auto Scaling Group (ASG) is configured using the Launch Template.
4. The Auto Scaling Group is associated with the Application Load Balancer Target Group.
5. Additional application instances can be launched based on the Auto Scaling Group configuration.

6. Monitoring Architecture

Amazon CloudWatch is used to monitor EC2 instance CPU utilization.

- A CloudWatch CPU utilization alarm is configured.
- A stress test is performed on the EC2 instance to generate CPU load.
- The alarm behaviour is observed through CloudWatch monitoring.

This helps understand how resource utilization can be monitored in an AWS environment.

7. AWS Architecture Diagram

The following diagram provides a visual overview of the application infrastructure, backend services, deployment workflow, scaling components and monitoring setup.

![VProfile AWS Lift and Shift Architecture](architecture-diagram.png)

8. Architecture Summary

The project demonstrates a multi-tier application deployment on AWS using a Lift & Shift approach.

The architecture separates the application, database, caching and message broker services across EC2 instances. The Application Load Balancer manages incoming HTTP traffic, while Route 53 supports internal DNS resolution.

Amazon S3 and AWS CLI are used in the application deployment workflow. AMI, Launch Template and Auto Scaling Group support application instance scaling, while CloudWatch provides CPU utilization monitoring.
