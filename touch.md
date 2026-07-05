# AWS Secure Infrastructure - Terraform

Infrastructure as Code implementation of a secure 3-tier AWS architecture.

## What This Deploys

- VPC with public/private subnets across 2 Availability Zones
- Internet Gateway + NAT Gateway for public/private internet access
- 3-tier Security Group architecture with security group chaining:
  - ALB Security Group (public-facing, HTTP/HTTPS)
  - App Server Security Group (chained from ALB)
  - Database Security Group (chained from App servers)

## Architecture

## Usage

```bash
terraform init
terraform plan
terraform apply
```

To customize region/CIDR:
```bash
terraform apply -var="aws_region=us-west-2" -var="vpc_cidr=10.1.0.0/16"
```

To tear down:
```bash
terraform destroy
```

## Files

- `main.tf` - Main infrastructure resources (VPC, subnets, security groups, etc.)
- `variables.tf` - Configurable input variables

## Security Design Principles

- **Least Privilege:** Security groups only open required ports
- **Security Group Chaining:** References (not hardcoded IPs) for dynamic, self-documenting rules
- **Network Segmentation:** Public/private tier separation
- **Defense in Depth:** Database only reachable from App tier, App only reachable from ALB tier