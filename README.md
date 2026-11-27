# AWS Terraform

A hands-on collection of Terraform configurations for provisioning and managing AWS infrastructure. This repository progresses through foundational concepts to reusable modules and practical architecture patterns.

## Repository Structure

| Path | Purpose |
|---|---|
| [`Day-01`](./Day-01) through [`Day-05`](./Day-05) | Daily Terraform exercises and infrastructure examples |
| [`modules`](./modules) | Reusable Terraform modules |
| [`environments`](./environments) | Environment-specific configuration |
| [`modules/network`](./modules/network) | Network and VPC resources |
| [`modules/compute`](./modules/compute) | Compute resources such as EC2 |
| [`modules/database`](./modules/database) | Database resources |
| [`modules/storage`](./modules/storage) | Storage resources |
| [`modules/security`](./modules/security) | IAM and security resources |
| [`modules/aws-alb-asg-lt`](./modules/aws-alb-asg-lt) | Application Load Balancer, Auto Scaling Group, and Launch Template resources |
| [`modules/DNS`](./modules/DNS) | DNS-related resources |

## Topics Covered

- AWS provider configuration
- Terraform resources and variables
- Networking and VPC architectures
- EC2 compute and Auto Scaling
- Application Load Balancers
- S3 storage and VPC endpoints
- IAM and security configuration
- Databases and DNS
- Reusable module design
- Environment separation

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/downloads) installed
- AWS account
- AWS CLI configured with appropriate credentials
- Required IAM permissions for the resources you deploy

## Getting Started

Clone the repository:

```bash
git clone https://github.com/bhushanD08/aws-terraform.git
cd aws-terraform
```

Choose an exercise or module, initialize Terraform, review the execution plan, and apply it:

```bash
cd Day-01
terraform init
terraform fmt -check
terraform validate
terraform plan
terraform apply
```

Repeat for other folders where applicable. Replace `Day-01` with the directory you want to use.

## Destroy Resources

Avoid leaving AWS resources running unintentionally:

```bash
terraform destroy
```

Always review the generated plan before applying or destroying infrastructure.

## Cost and Security Notice

Provisioning AWS resources can result in charges. Use least-privilege credentials, avoid committing secrets or AWS credentials, and destroy resources that are no longer needed.

## Author

Created and maintained by [Bhushan D.](https://github.com/bhushanD08)

## License

A license has not currently been added to this repository.
