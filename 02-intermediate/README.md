# 🔧 02 - Intermediate Terraform Concepts

This section covers intermediate Terraform features that enable more sophisticated infrastructure management and team collaboration.

## 📚 What You'll Learn

- **Modules** for code reusability and organization
- **Remote backends** for team collaboration and state management
- **Workspaces** for environment management
- **Provisioners** for resource configuration
- **Meta-arguments** for advanced resource control

## 🗂️ Section Contents

### [Modules](modules/)
Code organization and reusability:

#### [Custom Module](modules/custom-module/)
- Creating reusable modules
- Module structure and best practices
- Input variables and outputs
- Module versioning

#### [AWS VPC Module](modules/aws-vpc-module/)
- Using pre-built modules from Terraform Registry
- Module configuration and customization
- Module outputs and integration

### [Remote Backends](remote-backends/)
Team collaboration and state management:

#### [Provision Backend](remote-backends/provision-backend/)
- Setting up S3 backend for state storage
- DynamoDB table for state locking
- Backend configuration and security

#### [Use Backend](remote-backends/use-backend/)
- Configuring Terraform to use remote backend
- State migration and team workflows
- Best practices for remote state

### [Workspaces](workspaces/)
Environment management:
- Creating and managing workspaces
- Workspace-specific configurations
- Environment isolation strategies

### [Provisioners](provisioners/)
Resource configuration and initialization:
- File provisioners
- Local-exec provisioners
- Remote-exec provisioners
- Connection configurations
- Best practices and alternatives

### [Meta-Arguments](meta-arguments/)
Advanced resource control:
- `depends_on` for explicit dependencies
- `count` for resource replication
- `for_each` for dynamic resource creation
- `lifecycle` rules for resource management

## 🎯 Learning Path

1. **Start with Modules** - Learn code organization and reusability
2. **Explore Remote Backends** - Understand team collaboration
3. **Master Workspaces** - Learn environment management
4. **Use Provisioners** - Handle resource configuration
5. **Apply Meta-Arguments** - Control resource behavior

## 🏆 Exam Relevance

This section covers:
- **Domain 5: Provider Configuration** (modules)
- **Domain 4: State Management** (remote backends, workspaces)
- **Domain 6: Terraform Import** (provisioners)
- **Domain 7: Variables & Modules** (advanced module concepts)

## 🚀 Next Steps

After mastering these intermediate concepts, proceed to [03-advanced/](../03-advanced/) to learn about Terraform Cloud, Enterprise, and advanced features.

## 📖 Additional Resources

- [Terraform Modules Documentation](https://developer.hashicorp.com/terraform/language/modules)
- [Terraform Backends Documentation](https://developer.hashicorp.com/terraform/language/settings/backends)
- [Terraform Workspaces Documentation](https://developer.hashicorp.com/terraform/language/state/workspaces)
- [Terraform Provisioners Documentation](https://developer.hashicorp.com/terraform/language/resources/provisioners)
