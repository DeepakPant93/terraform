# 🏗️ 04 - Practical Terraform Examples

This section contains real-world Terraform implementations demonstrating various cloud providers and use cases.

## 📚 What You'll Learn

- **AWS infrastructure** provisioning with Terraform
- **Multi-service deployments** (EC2, VPC, Load Balancers)
- **Container orchestration** with Docker and Terraform
- **GitHub repository** management with Terraform
- **Production-ready** configurations and best practices

## 🗂️ Section Contents

### [AWS Basic](aws-basic/)
Simple AWS EC2 instance deployment:
- Basic EC2 instance creation
- Security group configuration
- Tagging strategies
- Output values

### [AWS EC2 with Nginx](aws-ec2-nginx/)
Complete web server deployment:
- EC2 instance with user data
- Nginx installation and configuration
- Security group for web traffic
- Bootstrap scripts

### [AWS Docker with Nginx](aws-docker-nginx/)
Containerized application deployment:
- Docker container deployment
- Nginx container configuration
- Container orchestration
- Service management

### [GitHub Repository](github-repo/)
Infrastructure as Code for GitHub:
- GitHub repository creation
- Branch protection rules
- Repository settings
- Team management

## 🎯 Learning Path

1. **Start with AWS Basic** - Learn fundamental AWS resource creation
2. **Explore EC2 with Nginx** - Understand application deployment
3. **Try Docker Deployment** - Learn container orchestration
4. **Manage GitHub Resources** - Apply Terraform to version control

## 🏆 Exam Relevance

This section demonstrates practical application of:
- **Domain 2: Terraform's Purpose & Multi-Cloud Support**
- **Domain 3: Terraform Workflow**
- **Domain 4: State Management**
- **Domain 5: Provider Configuration**

## 🚀 Prerequisites

Before running these examples:

1. **Install Terraform** locally
2. **Configure AWS credentials** (for AWS examples)
3. **Set up GitHub token** (for GitHub examples)
4. **Review each example's README** for specific requirements

## 🛠️ Running the Examples

Each example includes:
- `main.tf` - Main configuration file
- `variables.tf` - Input variables
- `outputs.tf` - Output values
- `README.md` - Detailed instructions

### Basic Workflow

```bash
# Navigate to an example directory
cd aws-basic/

# Initialize Terraform
terraform init

# Plan the deployment
terraform plan

# Apply the configuration
terraform apply

# Destroy resources when done
terraform destroy
```

## 🔒 Security Considerations

- **Never commit** AWS credentials or GitHub tokens
- **Use environment variables** for sensitive data
- **Review security groups** before applying
- **Clean up resources** after testing

## 🚀 Next Steps

After exploring these examples, proceed to [05-exam-preparation/](../05-exam-preparation/) to test your knowledge with practice questions.

## 📖 Additional Resources

- [AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [GitHub Provider Documentation](https://registry.terraform.io/providers/integrations/github/latest/docs)
- [Terraform Best Practices](https://developer.hashicorp.com/terraform/language/modules/develop)
