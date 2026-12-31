AWS Deployment Steps – VProfile Lift & Shift

1. AWS Account and Key Pair Setup

The AWS environment was prepared before launching the application infrastructure.

1. Access the AWS Management Console.
2. Create the EC2 key pair named "vprofile-prod-key".
3. Select RSA as the key pair type.
4. Download and securely store the private key for SSH access.
5. Configure AWS CLI access for the required AWS operations.

2. Security Group Configuration

Three security groups were configured to control communication between the load balancer, application server and backend services.

2.1 vprofile-ELB-SG

- HTTP (TCP 80) from Any IPv4 and Any IPv6.
- HTTPS (TCP 443) from Any IPv4 and Any IPv6.

The actual Application Load Balancer listener used HTTP on port 80. No HTTPS listener or SSL certificate was configured.

2.2 vprofile-app-sg

- Custom TCP port 8080 from "vprofile-ELB-SG".
- SSH port 22 from My IP.

2.3 vprofile-backend-sg

- MySQL port 3306 from "vprofile-app-sg".
- Memcached port 11211 from "vprofile-app-sg".
- RabbitMQ port 5672 from "vprofile-app-sg".
- SSH port 22 from My IP.

These rules restrict application and backend communication to the required sources.

3. EC2 Instance Launch

Four EC2 instances were launched to host the different application tiers.

3.1 Application Server

- Instance name: "vprofile-app01"
- Operating System: Ubuntu
- Instance type: t2.micro
- Application server: Apache Tomcat

3.2 Database Server

- Instance name: "vprofile-db01"
- Operating System: Amazon Linux 2023
- Instance type: t2.micro
- Database: MySQL

3.3 Caching Server

- Instance name: "vprofile-mc01"
- Operating System: Amazon Linux 2023
- Instance type: t2.micro
- Service: Memcached

3.4 Message Broker Server

- Instance name: "vprofile-rmq01"
- Operating System: Amazon Linux 2023
- Instance type: t2.micro
- Service: RabbitMQ

The respective security groups and key pair were used for instance access and communication.

4. Backend Services and Internal DNS Configuration

The backend services were configured on their respective EC2 instances.

1. Configure MySQL on "vprofile-db01".
2. Configure Memcached on "vprofile-mc01".
3. Configure RabbitMQ on "vprofile-rmq01".
4. Create a Route 53 Private Hosted Zone.
5. Configure internal DNS records for "db01", "mc01" and "rmq01".
6. Verify internal name resolution and connectivity from the application environment.

This allows the application to communicate with backend services using internal DNS names instead of depending directly on IP addresses.

5. VProfile Application Preparation and Maven Build

The VProfile Java application was prepared for deployment.

1. Access the application source code.
2. Review the required application configuration.
3. Build the application using Maven.
4. Generate the deployable WAR package.

The generated application artifact was named "vprofile-v2.war".

6. Amazon S3 and IAM Configuration

Amazon S3 was used to store the application WAR artifact before deployment.

1. Create an S3 bucket for the deployment artifact.
2. Configure the required IAM access for S3 operations.
3. Upload "vprofile-v2.war" to the S3 bucket.
4. Ensure the required permissions are available for the artifact transfer.

7. Transfer the WAR Artifact Using AWS CLI

AWS CLI was used to transfer the application artifact from Amazon S3 to the application EC2 instance.

1. Configure AWS CLI access.
2. Access the S3 bucket containing the WAR artifact.
3. Transfer the WAR file to "vprofile-app01".
4. Verify that the artifact is available on the application server.

8. Deploy the Application on Apache Tomcat

The application was deployed on the Tomcat server.

1. Connect to "vprofile-app01".
2. Stop the Tomcat service.
3. Place the WAR artifact in the appropriate Tomcat deployment directory.
4. Start the Tomcat service again.
5. Verify that the application is deployed and running.

9. Target Group and Application Load Balancer Configuration

The Application Load Balancer was configured to provide access to the application.

9.1 Target Group

1. Create a Target Group for the application instances.
2. Configure the target port as TCP 8080.
3. Configure health checks.
4. Register the application instance as a target.

9.2 Application Load Balancer

1. Create an Application Load Balancer.
2. Associate "vprofile-ELB-SG".
3. Configure an HTTP listener on port 80.
4. Forward incoming requests to the application Target Group.
5. Verify target health.

10. Application Verification

The application was accessed using the AWS-generated DNS name of the Application Load Balancer.

1. Open the ALB DNS name in a browser.
2. Verify that the VProfile application loads successfully.
3. Check the application response through the load balancer.

No custom domain was purchased or configured for this project.

11. AMI, Launch Template and Auto Scaling Group

Application instance scaling was configured using EC2 scaling services.

1. Create an Amazon Machine Image (AMI) from the configured application EC2 instance.
2. Create a Launch Template using the required instance configuration.
3. Create an Auto Scaling Group using the Launch Template.
4. Associate the Auto Scaling Group with the Application Load Balancer Target Group.
5. Configure the scaling capacity as required.

This setup provides a way to launch additional application instances using the defined template.

12. CloudWatch Monitoring and CPU Stress Test

Amazon CloudWatch was used to monitor EC2 CPU utilization.

1. Configure a CloudWatch CPU utilization alarm.
2. Install and run the stress utility on the application EC2 instance.
3. Generate CPU load to test the monitoring setup.
4. Observe CPU utilization metrics in CloudWatch.
5. Check the alarm behaviour during the stress test.

This exercise demonstrates how CloudWatch can help monitor EC2 resource utilization.

13. Deployment Workflow Diagram

The following diagram summarizes the complete AWS Lift & Shift workflow, from initial infrastructure setup through application deployment, scaling and monitoring.

![VProfile AWS Deployment Workflow](deployment-workflow.png)


14. Deployment Summary

The VProfile application was deployed on AWS using a Lift & Shift approach.

The infrastructure consisted of four EC2 instances for the application, database, caching and message broker tiers. Security Groups controlled network access, while Route 53 Private Hosted Zone provided internal DNS resolution.

Maven was used to build the application, Amazon S3 stored the WAR artifact, and AWS CLI transferred it to the Tomcat application server. An Application Load Balancer and Target Group provided application access.

AMI, Launch Template and Auto Scaling Group were used to configure application scaling. Amazon CloudWatch was used to monitor CPU utilization and observe alarm behaviour during a stress test.
