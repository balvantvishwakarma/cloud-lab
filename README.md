# Cloud Infrastructure Lab

<p align="center">
  <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS"/>
  <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure"/>
  <img src="https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white" alt="Terraform"/>
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker"/>
  <img src="https://img.shields.io/badge/Kubernetes-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white" alt="Kubernetes"/>
</p>

> **Hands-on cloud infrastructure labs** for practicing AWS and Azure architecture patterns. Each lab includes step-by-step instructions, Terraform configurations, validation scripts, and real-world scenarios covering VPC/VNet design, compute, storage, networking, IAM, and container orchestration.

## Lab Catalog

### AWS Labs
| Lab | Topic | Difficulty | Time |
|-----|-------|------------|------|
| VPC Design | Multi-AZ VPC with public/private subnets | Intermediate | 2h |
| EC2 Setup | Auto Scaling groups with ALB | Intermediate | 1.5h |
| EKS Cluster | Managed Kubernetes with node groups | Advanced | 3h |
| S3 Security | Bucket policies, encryption, versioning | Intermediate | 1h |
| IAM Mastery | Roles, policies, cross-account access | Advanced | 2h |
| RDS Setup | Multi-AZ PostgreSQL with read replicas | Intermediate | 1.5h |
| Lambda API | Serverless REST API with API Gateway | Intermediate | 2h |

### Azure Labs
| Lab | Topic | Difficulty | Time |
|-----|-------|------------|------|
| VNet Design | Hub-spoke topology with peering | Intermediate | 2h |
| AKS Cluster | Managed Kubernetes with Azure AD | Advanced | 3h |
| Storage | Blob, Files, Tables hands-on | Beginner | 1h |
| Azure AD | Users, groups, conditional access | Intermediate | 1.5h |
| SQL Database | Managed SQL with geo-replication | Intermediate | 1.5h |

## Quick Start

```bash
# Navigate to a lab
cd aws-labs/vpc

# Follow the README.md instructions
# Run Terraform
terraform init
terraform plan
terraform apply

# Validate with provided scripts
./validate.sh

# Clean up when done
terraform destroy
```

## Prerequisites

- AWS CLI configured
- Azure CLI configured
- Terraform 1.5+
- Docker
- kubectl
