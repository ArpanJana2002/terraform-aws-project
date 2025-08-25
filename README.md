<p align="center">
  <img src="https://www.terraform.io/assets/images/logo-hashicorp-3f10732f.svg" alt="Terraform Logo" width="120"/>
</p>

<h1 align="center">Terraform AWS Infrastructure Project</h1>

<p align="center">
  <a href="https://github.com/hashicorp/terraform">
    <img src="https://img.shields.io/badge/Terraform-v1.13%2B-623CE4?logo=terraform" alt="Terraform Version"/>
  </a>
  <a href="https://aws.amazon.com/">
    <img src="https://img.shields.io/badge/AWS-Deployed-FF9900?logo=amazon-aws" alt="AWS"/>
  </a>
  <a href="https://opensource.org/licenses/MPL-2.0">
    <img src="https://img.shields.io/badge/License-MPL%202.0-blue.svg" alt="License"/>
  </a>
</p>

---

This project uses [Terraform](https://www.terraform.io/) to provision a basic AWS infrastructure, including a VPC, subnets, security group, EC2 instances, S3 bucket, and an Application Load Balancer (ALB).

## Features

- **VPC** with two public subnets in different availability zones.
- **Internet Gateway** and **Route Table** for public internet access.
- **Security Group** allowing HTTP (80) and SSH (22) access.
- **Two EC2 Instances** (Ubuntu) with Apache web server and custom user data scripts.
- **S3 Bucket** for storage.
- **Application Load Balancer** forwarding HTTP traffic to both EC2 instances.
- **Outputs** the DNS name of the ALB.

## Project Structure

```
.
├── main.tf
├── provider.tf
├── variables.tf
├── userdata1.sh
├── userdata2.sh
├── .gitignore
├── .terraform.lock.hcl
```

## Prerequisites

- [Terraform](https://www.terraform.io/downloads.html) v1.13.0 or later
- AWS account and credentials configured (via environment variables or AWS CLI)

## Usage

1. **Clone the repository**

   ```sh
   git clone <repo-url>
   cd <project-directory>
   ```

2. **Initialize Terraform**

   ```sh
   terraform init
   ```

3. **Review the execution plan**

   ```sh
   terraform plan
   ```

4. **Apply the configuration**

   ```sh
   terraform apply
   ```

   Confirm with `yes` when prompted.

5. **Access the Application**

   After apply completes, Terraform will output the ALB DNS name. Open it in your browser to see the web servers.

## File Descriptions

- **main.tf**: Main infrastructure resources (VPC, subnets, EC2, ALB, etc.)
- **provider.tf**: AWS provider configuration.
- **variables.tf**: Input variables (e.g., VPC CIDR).
- **userdata1.sh / userdata2.sh**: Startup scripts for EC2 instances.
- **.gitignore**: Files and directories to exclude from version control.
- **.terraform.lock.hcl**: Provider dependency lock file.

## Clean Up

To destroy all resources created by this project:

```sh
terraform destroy
```

## Notes

- Ensure the S3 bucket name in `main.tf` is globally unique.
- The EC2 user data scripts install Apache and display instance metadata.
- Do **not** commit sensitive files (e.g., `terraform.tfstate`, `*.tfvars`) to version control.


**Author:** Arpan Jana 
**Contact:** https://www.linkedin.com/in/arpan-jana3007/

## License

This project is licensed under the [MPL 2.0](https://opensource.org/licenses/MPL-2.0).

---
