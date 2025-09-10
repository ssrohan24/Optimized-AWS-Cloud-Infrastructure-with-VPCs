# Optimized AWS Cloud Infrastructure with VPCs
> A secure and scalable AWS infrastructure project leveraging VPCs, Load Balancers, and Auto Scaling to ensure high availability and performance.

---

## 🚀 Features / Key Highlights
- Designed a **custom VPC** with public and private subnets across multiple Availability Zones for fault tolerance.  
- Configured **NAT Gateways** to enable secure outbound internet access for private subnet instances.  
- Implemented **Application Load Balancer (ALB)** with HTTPS termination and intelligent traffic routing.  
- Deployed **Auto Scaling Groups (ASG)** to provide elasticity and self-healing for application servers.  
- Strengthened security with **IAM roles, Security Groups, and Network ACLs** following least-privilege access.  

---

## 🛠️ Tech Stack
| Category        | Technologies                                                                 |
|-----------------|----------------------------------------------------------------------------|
| **AWS Services** | VPC, EC2, Application Load Balancer (ALB), NAT Gateway, Auto Scaling, IAM |
| **Security**     | Security Groups, NACLs, Bastion Host                                       |
| **Infra Design** | Multi-AZ Deployment, High Availability, Fault Tolerance                    |

---

## 🏗️ Architecture Diagram / Flow
![aws-vpc-architecture](https://github.com/user-attachments/assets/ab4a4f3c-d5fe-40c6-9fc1-12e859886e2a)

---

## ⚙️ Setup & Deployment Guide
```bash
# Clone the repository
git clone https://github.com/ssrohan24/Optimized-AWS-Cloud-Infrastructure-with-VPCs.git

# Navigate into project folder
cd Optimized-AWS-Cloud-Infrastructure-with-VPCs

# Review provided IaC templates / scripts
# Deploy infrastructure via AWS CLI, CloudFormation, or Terraform
