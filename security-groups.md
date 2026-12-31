Security Group Configuration

1. Overview

Three security groups were configured for the VProfile AWS Lift & Shift deployment.

These security groups control inbound traffic between the Application Load Balancer, application EC2 instance and backend services.

2. Load Balancer Security Group

2.1 Security Group Name

"vprofile-ELB-SG"

2.2 Purpose

Controls incoming HTTP and HTTPS traffic directed towards the Application Load Balancer.

2.3 Inbound Rules

- HTTP — TCP 80 — Anywhere IPv4 ("0.0.0.0/0")
- HTTP — TCP 80 — Anywhere IPv6 ("::/0")
- HTTPS — TCP 443 — Anywhere IPv4 ("0.0.0.0/0")
- HTTPS — TCP 443 — Anywhere IPv6 ("::/0")

3. Application Security Group

3.1 Security Group Name

"vprofile-app-sg"

3.2 Purpose

Controls access to the application EC2 instance running Apache Tomcat.

3.3 Inbound Rules

- Custom TCP — Port 8080 — Source: "vprofile-ELB-SG"
- SSH — TCP 22 — Source: My IP

4. Backend Security Group

4.1 Security Group Name

"vprofile-backend-sg"

4.2 Purpose

Controls access to the backend services from the application tier.

4.3 Inbound Rules

- MySQL — TCP 3306 — Source: "vprofile-app-sg"
- Memcached — TCP 11211 — Source: "vprofile-app-sg"
- RabbitMQ — TCP 5672 — Source: "vprofile-app-sg"
- SSH — TCP 22 — Source: My IP

5. Security Group Communication Flow

5.1 Application Traffic Flow

Internet → Application Load Balancer → Application EC2 → Backend Services

5.2 Rule Explanation

- The load balancer security group allows incoming web traffic.
- The application security group allows traffic on port 8080 only from the load balancer security group.
- The backend security group allows the application tier to communicate with MySQL, Memcached and RabbitMQ.
- SSH access is restricted to the configured My IP source.

5.3 Important Configuration Note

Although inbound HTTPS rules were present in "vprofile-ELB-SG", the deployment used an HTTP listener on port 80. An HTTPS listener and SSL certificate were not configured.

6. Summary

The security groups provide controlled communication between the different application tiers.

Using security group references as traffic sources allows communication to be controlled based on the security group associated with an instance rather than depending on a fixed private IP address.
