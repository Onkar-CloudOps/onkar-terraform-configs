# Terraform Configs for AWS

A collection of Terraform configurations for provisioning AWS infrastructure as code. The repository covers core AWS resources (VPC, EC2, S3, IAM), a small static website project, and hands-on examples of key Terraform concepts such as variables, modules, remote backends, workspaces and data sources.

![Terraform](https://img.shields.io/badge/Terraform-IaC-7B42BC?logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonaws&logoColor=white)

## Repository structure

### AWS infrastructure

| Folder | Description |
|---|---|
| `aws-vpc` | VPC networking setup |
| `aws-ec2` | EC2 instance provisioning |
| `aws-vpc-ec2-nginx` | EC2 instance with Nginx inside a custom VPC |
| `aws-s3` | S3 bucket configuration |
| `aws-IAM-management` | IAM users, roles and policies |
| `proj-static-website` | Static website project on AWS |

### Terraform concepts and practice

| Folder | Topic |
|---|---|
| `tf-variables` | Input variables and values |
| `tf-data-sources` | Using data sources to read existing resources |
| `tf-functions` | Built-in Terraform functions |
| `tf-operators-exps` | Operators and expressions |
| `tf-multi-resources` | Creating multiple resources |
| `tf-backend` | Remote state backend |
| `tf-cli-workspace` | Workspaces with the Terraform CLI |
| `tf-module-vpc` | Using a VPC module |
| `tf-own-module-VPC` | Writing a custom VPC module |
| `testing-local-module` | Testing a local module |
| `tf-test` | Testing Terraform configurations |

## Prerequisites

- [Terraform](https://developer.hashicorp.com/terraform/install) installed
- An AWS account with permissions to create the resources
- [AWS CLI](https://aws.amazon.com/cli/) configured:

```bash
aws configure
```

## Usage

Go into the folder you want to deploy, then run:

```bash
cd aws-vpc        # example folder

terraform init      # download providers and modules
terraform fmt       # format the code
terraform validate  # check the configuration
terraform plan      # preview the changes
terraform apply     # create the resources
```

To remove everything when you're done:

```bash
terraform destroy
```

## Best practices followed

- Infrastructure defined as code for consistent, repeatable environments
- Reusable modules and input variables
- Remote state backend for safe state management
- Separate folder for each use case

## Security notes

- Never commit AWS access keys or secrets.
- Do not commit `*.tfstate`, `*.tfstate.backup` or `*.tfvars` files that contain sensitive values.
- Use IAM roles and least-privilege policies.
- Resources created by these examples may incur AWS charges. Run `terraform destroy` after testing.

Recommended `.gitignore`:

```
.terraform/
*.tfstate
*.tfstate.*
*.tfvars
crash.log
```

## Author

**Onkar**, AWS Cloud & DevOps Engineer
GitHub: [@Onkar-iOS](https://github.com/Onkar-iOS)
