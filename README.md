# AWS Infrastructure with Terraform

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazon-aws&logoColor=white)

## 📋 Overview

This project provisions a complete AWS infrastructure using Terraform, including VPC, subnets, security groups, and an EC2 instance running Nginx web server.

## 🏗️ Architecture

```
                    Internet
                        │
                        ▼
                Internet Gateway
                        │
                        ▼
                    Public Subnet
                        │
                        ▼
                  EC2 Instance (Nginx)
                        │
                  Security Group
```

## 🚀 Infrastructure Components

- **VPC**: Custom Virtual Private Cloud (10.0.0.0/16)
- **Public Subnet**: Internet-accessible subnet (10.0.1.0/24)
- **Internet Gateway**: Enables internet connectivity
- **Route Table**: Routes traffic to/from internet
- **Security Group**: Allows HTTP (80), HTTPS (443), and SSH (22)
- **EC2 Instance**: Ubuntu server with Nginx installed
- **Elastic IP**: Static public IP for the instance

## 📁 Project Structure

```
terraform-aws-infrastructure/
├── main.tf           # Main infrastructure configuration
├── variables.tf      # Input variables
├── outputs.tf        # Output values
├── .gitignore       # Git ignore file
├── LICENSE          # MIT License
└── README.md        # This file
```

## 🛠️ Prerequisites

- AWS Account
- AWS CLI configured with credentials
- Terraform >= 1.0 installed

## ⚡ Quick Start

### 1. Clone the repository

```bash
git clone https://github.com/Mahmoudd4/terraform-aws-infrastructure.git
cd terraform-aws-infrastructure
```

### 2. Initialize Terraform

```bash
terraform init
```

### 3. Review the plan

```bash
terraform plan
```

### 4. Apply the configuration

```bash
terraform apply
```

Type `yes` when prompted to confirm.

### 5. Access your web server

After deployment completes, you'll see the web server URL in the outputs:

```bash
Outputs:

web_url = "http://XX.XXX.XXX.XXX"
```

Visit this URL in your browser to see the Nginx welcome page!

## 🎛️ Configuration

### Customize Variables

Edit `variables.tf` or create a `terraform.tfvars` file:

```hcl
aws_region          = "us-west-2"
project_name        = "my-project"
environment         = "dev"
instance_type       = "t2.small"
```

### Supported Regions

- us-east-1 (default)
- us-west-2
- eu-west-1
- ap-southeast-1
- Any AWS region

## 📊 Outputs

After successful deployment, you'll get:

- `vpc_id`: ID of the created VPC
- `public_subnet_id`: ID of the public subnet
- `instance_id`: EC2 instance ID
- `instance_public_ip`: Public IP address
- `web_url`: URL to access the web server

## 💰 Cost Estimation

Approximate monthly cost (us-east-1):
- t2.micro (Free Tier eligible): $0 - $8.50/month
- VPC, Subnet, Internet Gateway: FREE
- Data transfer: ~$0.09/GB

**Total**: $0-10/month (Free tier eligible)

## 🔒 Security Features

- ✅ Security group with minimal required ports
- ✅ Public subnet for web-facing resources
- ✅ Latest Ubuntu AMI automatically selected
- ✅ User data script for automated setup

## 🧹 Cleanup

To destroy all resources:

```bash
terraform destroy
```

Type `yes` when prompted.

⚠️ **Warning**: This will delete all resources created by Terraform.

## 📝 Notes

- The EC2 instance is publicly accessible
- Nginx is automatically installed and started
- SSH access is enabled (port 22)
- Instance uses latest Ubuntu 22.04 LTS AMI

## 🤝 Contributing

Feel free to submit issues and pull requests!

## 📄 License

This project is licensed under the MIT License.

## 👤 Author

**Mahmoud Hossam**
- LinkedIn: [linkedin.com/in/mah-hossam](https://linkedin.com/in/mah-hossam/)
- GitHub: [@Mahmoudd4](https://github.com/Mahmoudd4)
- Email: Mahmoudhossam1101@gmail.com

## 🙏 Acknowledgments

- HashiCorp for Terraform
- AWS Documentation
- DevOps Community

---

⭐ **If you find this helpful, please star the repository!**
