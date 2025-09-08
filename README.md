# 🏗️ Terraform Learning Repository

A comprehensive collection of Terraform resources, examples, and exam preparation materials for the **HashiCorp Certified: Terraform Associate (003)** certification.

## 🎯 Repository Overview

This repository is designed to take you from Terraform beginner to certified professional through structured learning paths, practical examples, and comprehensive exam preparation materials.

## 📚 Learning Paths

### 🚀 Quick Start
- **New to Terraform?** Start with [01-fundamentals/](01-fundamentals/)
- **Preparing for certification?** Jump to [05-exam-preparation/](05-exam-preparation/)
- **Need practical examples?** Check [04-practical-examples/](04-practical-examples/)

### 📖 Structured Learning (Recommended Order)

1. **[01-fundamentals/](01-fundamentals/)** - Core concepts, commands, and basic configuration
2. **[02-intermediate/](02-intermediate/)** - Modules, remote backends, and advanced features
3. **[03-advanced/](03-advanced/)** - Terraform Cloud, Enterprise, and complex scenarios
4. **[04-practical-examples/](04-practical-examples/)** - Real-world implementations
5. **[05-exam-preparation/](05-exam-preparation/)** - Certification study materials
6. **[06-reference/](06-reference/)** - Quick reference and documentation

## 🏆 Certification Focus

This repository specifically prepares you for the **HashiCorp Certified: Terraform Associate (003)** exam with:
- Comprehensive study guides
- Practice questions and scenarios
- Domain-specific breakdowns
- Cheat sheets and quick references

## 🛠️ Prerequisites

- Basic understanding of cloud computing
- AWS account (for practical examples)
- Terraform installed locally
- Git for version control

## 🚀 Getting Started

1. **Clone the repository**
2. **Choose your learning path** based on your experience level
3. **Follow the README files** in each section for detailed instructions
4. **Practice with examples** in the practical-examples section
5. **Test your knowledge** with practice questions

## 📁 Repository Structure

| Directory | Purpose | Target Audience |
|-----------|---------|-----------------|
| `01-fundamentals/` | Core Terraform concepts | Beginners |
| `02-intermediate/` | Advanced features | Intermediate users |
| `03-advanced/` | Enterprise features | Advanced users |
| `04-practical-examples/` | Real-world implementations | All levels |
| `05-exam-preparation/` | Certification resources | Exam candidates |
| `06-reference/` | Quick reference | All users |

## 🎓 Exam Domains Covered

### 1. Infrastructure as Code (IaC)
- Benefits of IaC
- Terraform vs alternatives (Ansible, CloudFormation)

### 2. Terraform's Purpose & Multi-Cloud Support
- Multi-cloud capabilities
- Value propositions

### 3. Core Terraform Workflow
- `terraform init`, `plan`, `apply`, `destroy`
- State management commands

### 4. State Management
- State file operations
- Remote state backends

### 5. Provider Configuration
- Multiple providers
- Provider discovery

### 6. Terraform Import
- Importing existing infrastructure

### 7. Variables & Modules
- Variable precedence
- Module creation and usage

### 8. Terraform Cloud
- Cloud features and workflows

### 9. Code Management Commands
- `terraform fmt`, `validate`

### 10. Advanced Commands
- `terraform login/logout`, `console`, `output`, `show`, `graph`

## 🏗️ Terraform Basic Commands

| Command | Description |
|---------|-------------|
| `terraform init` | Initializes a Terraform working directory |
| `terraform plan` | Shows the changes that will be applied to your infrastructure |
| `terraform apply` | Applies the planned changes to your infrastructure |
| `terraform destroy` | Destroys the managed infrastructure |
| `terraform validate` | Validates the configuration files in a directory |
| `terraform apply --auto-approve` | Applies the changes without user input |
| `terraform graph` | Generates a dependency graph of your Terraform configuration |
| `terraform output` | Displays the output values of your Terraform configuration |
| `terraform state list` | Lists the resources in your Terraform state file |
| `terraform state show` | Displays the details of a specific resource in your state file |
| `terraform fmt` | Formats Terraform configuration files |
| `terraform console` | Opens a Terraform console for debugging and testing |
| `terraform workspace` | Manages Terraform workspaces |
| `terraform refresh` | Refreshes the state of managed resources |

## 🌐 AWS Provider Setup

### How to Generate AWS Access Key and Secret Key

To use Terraform with AWS, you need an IAM user with programmatic access:

1. Sign in to the AWS Management Console
2. Go to **IAM** > **Users**
3. Select or create a user, and attach necessary permissions
4. Under **Security credentials**, click **Create access key**
5. Save the **Access key ID** and **Secret access key** securely

### Configuring AWS Credentials

Store your credentials in the `~/.aws/credentials` file:

```toml
[default]
aws_access_key_id = your-access-key
aws_secret_access_key = your-secret-key
region = ap-south-1
```

## 🎥 Video References

1. [Terraform Tutorial for Beginners](https://www.youtube.com/watch?v=S9mohJI_R34)
2. [AWS Provider Setup](https://www.youtube.com/watch?v=4JYtAf4M88Y)

## 🤝 Contributing

Contributions are welcome! Please read the contributing guidelines and submit pull requests for improvements.

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🔗 Useful Links

- [Terraform Documentation](https://developer.hashicorp.com/terraform/docs)
- [HashiCorp Certification](https://www.hashicorp.com/certification/terraform-associate)
- [Terraform Registry](https://registry.terraform.io/)
- [AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)

## 📚 Additional Resources

- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform Documentation](https://www.terraform.io/docs)

### Local Setup

1. Install Terraform: https://developer.hashicorp.com/terraform/install
2. Configure AWS credentials: https://registry.terraform.io/providers/hashicorp/aws/latest/docs#authentication
3. Go to each folder and run `terraform init`