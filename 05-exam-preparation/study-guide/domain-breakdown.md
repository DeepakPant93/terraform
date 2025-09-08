# 📊 Terraform Associate Exam Domain Breakdown

## 🎯 Domain 1: Infrastructure as Code (IaC) - 15%

### Key Concepts
- **Definition**: Managing infrastructure through code rather than manual processes
- **Benefits**: Consistency, versioning, automation, repeatability
- **Declarative vs Imperative**: Terraform uses declarative approach

### Terraform vs Alternatives

| Tool | Type | Approach | Use Case |
|------|------|----------|----------|
| **Terraform** | IaC | Declarative | Multi-cloud provisioning |
| **Ansible** | Configuration Management | Imperative | Configuration and orchestration |
| **CloudFormation** | IaC | Declarative | AWS-only provisioning |
| **Pulumi** | IaC | Imperative/Declarative | Multi-cloud with programming languages |

### Exam Focus Areas
- Understand IaC benefits and use cases
- Compare Terraform to other tools
- Recognize when to use Terraform vs alternatives

---

## 🌐 Domain 2: Terraform's Purpose & Multi-Cloud Support - 10%

### Key Concepts
- **Multi-cloud capabilities**: Manage resources across different cloud providers
- **Provider ecosystem**: 100+ providers available
- **State management**: Single state file for all resources
- **Consistent workflow**: Same commands across all providers

### Value Propositions
- **Unified workflow** across cloud providers
- **State management** for complex infrastructure
- **Module ecosystem** for code reusability
- **Community support** and documentation

### Exam Focus Areas
- Understand Terraform's multi-cloud capabilities
- Recognize Terraform's value propositions
- Know when Terraform is the right choice

---

## ⚙️ Domain 3: Terraform Workflow - 25%

### Core Commands

| Command | Purpose | Key Options |
|---------|---------|-------------|
| `terraform init` | Initialize working directory | `-upgrade`, `-backend-config` |
| `terraform plan` | Preview changes | `-out`, `-var`, `-target` |
| `terraform apply` | Apply changes | `-auto-approve`, `-var-file` |
| `terraform destroy` | Destroy infrastructure | `-target`, `-var` |

### Workflow Best Practices
1. **Always run `terraform plan`** before `apply`
2. **Use `-out` flag** to save plans
3. **Review changes** before applying
4. **Use `-target`** for specific resources when needed

### Exam Focus Areas
- Master core workflow commands
- Understand command options and flags
- Know workflow best practices
- Recognize when to use specific commands

---

## 💾 Domain 4: State Management - 20%

### State File Operations

| Command | Purpose |
|---------|---------|
| `terraform state list` | List resources in state |
| `terraform state show` | Show resource details |
| `terraform state mv` | Move resources in state |
| `terraform state rm` | Remove resources from state |
| `terraform state pull` | Download current state |
| `terraform state push` | Upload state to backend |

### Remote State Backends
- **S3 + DynamoDB**: Most common for AWS
- **Azure Storage**: For Azure environments
- **Google Cloud Storage**: For GCP environments
- **Terraform Cloud**: Managed state solution

### State Locking
- **Purpose**: Prevent concurrent modifications
- **DynamoDB**: For S3 backend
- **Azure Storage**: Built-in locking
- **Terraform Cloud**: Managed locking

### Exam Focus Areas
- Master state management commands
- Understand remote backends
- Know state locking mechanisms
- Recognize state-related issues

---

## 🔌 Domain 5: Provider Configuration - 10%

### Provider Requirements
```hcl
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 4.0"
    }
  }
}
```

### Multiple Providers
```hcl
provider "aws" {
  region = "us-west-2"
  alias  = "west"
}

provider "aws" {
  region = "us-east-1"
  alias  = "east"
}
```

### Provider Authentication
- **AWS**: Access keys, IAM roles, profiles
- **Azure**: Service principal, managed identity
- **GCP**: Service account, application default credentials

### Exam Focus Areas
- Understand provider configuration syntax
- Know how to configure multiple providers
- Recognize authentication methods
- Understand provider versioning

---

## 📥 Domain 6: Terraform Import - 5%

### Import Command
```bash
terraform import <resource_type>.<resource_name> <resource_id>
```

### Import Process
1. **Add resource** to configuration
2. **Run import command** to bring into state
3. **Verify configuration** matches actual resource
4. **Run plan** to ensure no changes needed

### Common Import Scenarios
- **Existing infrastructure** management
- **Migration** from other tools
- **State recovery** after corruption
- **Resource recreation** after accidental deletion

### Exam Focus Areas
- Understand import command syntax
- Know when to use import
- Recognize import limitations
- Understand import process

---

## 📦 Domain 7: Variables & Modules - 10%

### Variable Types
- **string**: Text values
- **number**: Numeric values
- **bool**: True/false values
- **list**: Ordered collections
- **map**: Key-value pairs
- **object**: Complex structures

### Variable Precedence (Highest to Lowest)
1. **Command line** (`-var`)
2. **Environment variables** (`TF_VAR_`)
3. **Variable files** (`-var-file`)
4. **Default values** in variable blocks

### Module Structure
```
module/
├── main.tf
├── variables.tf
├── outputs.tf
└── README.md
```

### Module Usage
```hcl
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  version = "3.19.0"
  
  name = "my-vpc"
  cidr = "10.0.0.0/16"
}
```

### Exam Focus Areas
- Master variable types and precedence
- Understand module creation and usage
- Know module versioning
- Recognize variable scoping

---

## ☁️ Domain 8: Terraform Cloud - 5%

### Key Features
- **Remote state management**
- **Remote execution**
- **Team collaboration**
- **Policy as Code** (Sentinel)
- **Cost estimation**
- **Drift detection**

### Workspaces
- **Local workspaces**: `terraform workspace`
- **Cloud workspaces**: Managed in Terraform Cloud
- **Environment management**: Different workspaces for different environments

### Remote Operations
- **CLI-driven**: `terraform login` + remote backend
- **UI-driven**: Web interface for operations
- **API-driven**: Programmatic access

### Exam Focus Areas
- Understand Terraform Cloud features
- Know workspace management
- Recognize remote operation benefits
- Understand team collaboration features

---

## 🛠️ Domain 9: Code Management Commands - 5%

### Formatting
```bash
terraform fmt
terraform fmt -recursive
terraform fmt -diff
```

### Validation
```bash
terraform validate
terraform validate -json
```

### Best Practices
- **Always format** code before committing
- **Validate** configurations before applying
- **Use consistent** formatting across team
- **Automate** formatting in CI/CD

### Exam Focus Areas
- Master formatting commands
- Understand validation process
- Know best practices
- Recognize command options

---

## 🔧 Domain 10: Advanced Commands - 5%

### Console
```bash
terraform console
# Interactive console for testing expressions
```

### Output
```bash
terraform output
terraform output -json
terraform output <output_name>
```

### Show
```bash
terraform show
terraform show -json
terraform show <plan_file>
```

### Graph
```bash
terraform graph
terraform graph | dot -Tpng > graph.png
```

### Login/Logout
```bash
terraform login
terraform logout
```

### Exam Focus Areas
- Understand advanced command purposes
- Know when to use each command
- Recognize command options
- Understand output formats

---

## 🎯 Study Priorities

### High Priority (Focus 60% of study time)
1. **Terraform Workflow** (25%) - Core commands and workflow
2. **State Management** (20%) - State operations and backends
3. **Infrastructure as Code** (15%) - Concepts and comparisons

### Medium Priority (Focus 30% of study time)
4. **Variables & Modules** (10%) - Configuration and reusability
5. **Provider Configuration** (10%) - Multi-provider setups

### Low Priority (Focus 10% of study time)
6. **Terraform Cloud** (5%) - Cloud features
7. **Terraform Import** (5%) - Importing existing resources
8. **Code Management** (5%) - Formatting and validation
9. **Advanced Commands** (5%) - Specialized commands

## 📚 Study Tips

1. **Hands-on practice** is essential for all domains
2. **Understand the "why"** behind each concept
3. **Practice with different providers** to understand multi-cloud
4. **Use real-world scenarios** to reinforce learning
5. **Review official documentation** for each domain
6. **Take practice exams** to identify weak areas
7. **Focus on high-priority domains** but don't ignore others
