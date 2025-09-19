# AWS VPC Production-Grade Setup: Public & Private Subnets, Bastion Host, ASG, and Load Balancer

## 1. VPC Creation with Public and Private Subnets in 2 AZs

- **Create a VPC** (e.g., `10.0.0.0/16`).
- **Create 2 Public Subnets** (e.g., `10.0.1.0/24` in AZ1, `10.0.2.0/24` in AZ2).
- **Create 2 Private Subnets** (e.g., `10.0.11.0/24` in AZ1, `10.0.12.0/24` in AZ2).
- **Create an Internet Gateway** and attach it to the VPC.
- **Route Table for Public Subnets:** Add a route to the Internet Gateway and associate with public subnets.
- **Route Table for Private Subnets:** No direct route to the Internet Gateway (for isolation).

---

## 2. Auto Scaling Group with EC2 Instances in Each AZ

- **Create a Launch Template** for EC2 instances (Amazon Linux 2 or Ubuntu).
- **Create an Auto Scaling Group (ASG):**
  - Use the launch template.
  - Set minimum, maximum, and desired capacity to 2 (one per AZ).
  - Select the two private subnets for the ASG.

---

## 3. Security Group for EC2 Instances

- **Create a Security Group** for EC2 instances with these inbound rules:
  - TCP 22 (SSH) – from Bastion host’s security group or your IP.
  - TCP 80 (HTTP) – from Load Balancer’s security group or `0.0.0.0/0` if public.
  - TCP 8080 – as needed (e.g., from Load Balancer or your IP).
- **Attach this security group** to the EC2 instances via the launch template.

---

## 4. Bastion Host in a Public Subnet

- **Launch a Bastion Host EC2 instance** in one of the public subnets.
- **Assign a public IP** to the Bastion host.
- **Security Group for Bastion Host:**
  - TCP 22 (SSH) – from your IP.
  - No need for HTTP/HTTPS unless required for management.

---

## 5. Copy PEM File to Bastion Host

- **Use SCP or SSM** to copy your EC2 key pair PEM file from your local machine to the Bastion host.
- **Example command:**
  ```sh
  scp -i <local-key.pem> <local-key.pem> ec2-user@<bastion-public-ip>:/home/ec2-user/
  ```
- **Set permissions** on the PEM file (`chmod 400 <local-key.pem>`).

---

## 6. Deploy Simple Python HTTP Server on Private EC2s

- **SSH from Bastion Host** to private EC2 instances using the PEM file.
- **Install Python (if not present):**
  ```sh
  sudo yum install python3 -y
  ```
- **Start HTTP server:**
  ```sh
  python3 -m http.server 80
  # or for port 8080
  python3 -m http.server 8080
  ```
- **Ensure security group allows inbound traffic on the chosen port.**

---

## 7. Create Load Balancer in Public Subnets

- **Create an Application Load Balancer (ALB):**
  - Select both public subnets.
  - Assign a security group allowing inbound HTTP (80) and/or 8080.
- **Create a Target Group:**
  - Register the private EC2 instances (from ASG) as targets.
  - Use health checks on the appropriate port.
- **Listener Rules:**
  - Forward HTTP/8080 traffic to the target group.

---

## Summary Diagram

- **Public Subnets:** Bastion Host, Load Balancer
- **Private Subnets:** EC2 instances (ASG)
- **Security:** Bastion for SSH, ALB for HTTP/8080, strict security groups
- **Access:** SSH to Bastion → SSH to Private EC2s; HTTP/8080 via ALB

---

Let me know if you need Terraform/CloudFormation scripts, AWS CLI commands, or a visual diagram for this setup!
