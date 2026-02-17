# AWS Multi-Tier Cloud Web Application ☁️

## Project Overview
This project demonstrates the design and deployment of a scalable, secure AWS-based multi-tier architecture for a student records web application.

The focus of this project was cloud infrastructure design, security configuration, and high availability — not application development.

---

## Architecture Components
- Amazon VPC (custom networking)
- Public & Private Subnets (Multi-AZ)
- Amazon EC2 (Application Server)
- Amazon RDS – MySQL (Database Layer)
- AWS Secrets Manager (Credential Security)
- Application Load Balancer
- Auto Scaling Group
- Security Groups & IAM Roles

---

## Security & Best Practices
- Database deployed in private subnet
- No public RDS access
- IAM role-based secret access
- Principle of least privilege
- Traffic distributed using Load Balancer
- Auto Scaling based on CPU metrics

---

## Scalability & High Availability
- Multi-AZ deployment
- Load balancing across EC2 instances
- Auto Scaling policies configured
- Health checks enabled

---

## Cost Estimation
Estimated monthly cost: ~$55
Estimated yearly cost: ~$660

---

## My Role
- Designed AWS infrastructure architecture
- Configured networking and security
- Deployed EC2, RDS, ALB, ASG
- Implemented secure database credential handling
- Tested scaling and fault tolerance
