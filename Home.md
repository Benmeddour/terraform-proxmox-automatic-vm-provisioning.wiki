# Terraform Knowledge Guide

## 📚 Table of Contents

1. [What is Terraform?](#what-is-terraform)
2. [Key Concepts and Terminology](#key-concepts-and-terminology)
3. [Terraform Use Cases](#terraform-use-cases)
4. [Terraform vs Ansible in Provisioning](#terraform-vs-ansible-in-provisioning)
5. [When to Use Terraform](#when-to-use-terraform)
6. [Best Practices](#best-practices)
7. [Learning Resources](#learning-resources)

## 🔧 What is Terraform?

**Terraform** is an open-source Infrastructure as Code (IaC) tool developed by HashiCorp that enables you to define, provision, and manage cloud and on-premises infrastructure using a declarative configuration language called **HashiCorp Configuration Language (HCL)**.

> For more information about declarative languages, see: [Imperative vs Declarative Programming](https://github.com/Benmeddour/terraform-proxmox-automatic-vm-provisioning/wiki/Imperative-vs-Declarative-Programming)

### Key Characteristics:

- **Declarative**: You describe the desired end state, not the steps to get there
- **Cloud-agnostic**: Works with 3000+ providers (AWS, Azure, GCP, Proxmox, VMware, etc.)
- **State-aware**: Maintains a state file to track infrastructure changes
- **Plan-before-apply**: Shows you what changes will be made before executing them
- **Immutable infrastructure**: Promotes replacing rather than modifying resources

### Core Workflow:

```
Write → Plan → Apply → Manage
  ↓      ↓      ↓       ↓
 .tf → terraform → Real → State
files    plan    Infra   File
```

## 🏗️ Key Concepts and Terminology

### **1. Configuration Files (.tf)**

```hcl
resource "proxmox_vm_qemu" "web_server" {
  name        = "web-01"
  target_node = "pmox01"
  clone       = "ubuntu-template"
  cores       = 2
  memory      = 4096
}
```

### **2. Providers**

- Plugins that interact with APIs of cloud platforms
- Examples: `proxmox`, `aws`, `azurerm`, `google`

### **3. Resources**

- Infrastructure components you want to create/manage
- Examples: VMs, networks, storage, security groups

### **4. Variables**

```hcl
variable "vm_count" {
  description = "Number of VMs to create"
  type        = number
  default     = 3
}
```

### **5. State File**

- JSON file tracking real-world infrastructure
- Maps configuration to actual resources
- Enables change detection and planning

### **6. Modules**

- Reusable Terraform configurations
- Encapsulate common patterns
- Promote code reuse and standardization

## 🎯 Terraform Use Cases

### **1. Infrastructure Provisioning**

```hcl
# Create entire environments from scratch
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
}

resource "aws_subnet" "web" {
  vpc_id     = aws_vpc.main.id
  cidr_block = "10.0.1.0/24"
}
```

**Best for:**

- ✅ Creating new infrastructure from scratch
- ✅ Spinning up entire environments (dev/staging/prod)
- ✅ Disaster recovery scenarios

### **2. Multi-Cloud Deployments**

```hcl
# Deploy across multiple cloud providers
provider "aws" {
  region = "us-west-2"
}

provider "azurerm" {
  features {}
}

provider "proxmox" {
  pm_api_url = "https://proxmox.local:8006/api2/json"
}
```

**Best for:**

- ✅ Hybrid cloud strategies
- ✅ Avoiding vendor lock-in
- ✅ Geographic distribution

### **3. Environment Consistency**

```hcl
# Same configuration for all environments
module "environment" {
  source = "./modules/web-app"

  environment = var.environment # dev/staging/prod
  instance_count = var.environment == "prod" ? 5 : 2
}
```

**Best for:**

- ✅ Ensuring dev/staging matches production
- ✅ Reducing environment drift
- ✅ Standardizing deployments

### **4. Infrastructure Scaling**

```hcl
# Scale infrastructure based on demand
resource "aws_autoscaling_group" "web" {
  min_size         = 2
  max_size         = 10
  desired_capacity = var.desired_capacity
}
```

**Best for:**

- ✅ Auto-scaling groups
- ✅ Dynamic resource allocation
- ✅ Cost optimization

### **5. Compliance and Governance**

```hcl
# Enforce security policies through code
resource "aws_s3_bucket" "data" {
  bucket = var.bucket_name

  server_side_encryption_configuration {
    rule {
      apply_server_side_encryption_by_default {
        sse_algorithm = "AES256"
      }
    }
  }
}
```

**Best for:**

- ✅ Security compliance
- ✅ Policy enforcement
- ✅ Audit trails

### **6. Cost Management**

```hcl
# Right-size resources automatically
resource "aws_instance" "web" {
  instance_type = var.environment == "prod" ? "t3.large" : "t3.micro"

  tags = {
    Environment = var.environment
    CostCenter  = var.cost_center
  }
}
```

**Best for:**

- ✅ Resource optimization
- ✅ Cost tracking and allocation
- ✅ Scheduled resource management

## ⚔️ Terraform vs Ansible in Provisioning

### **Terraform Advantages for Provisioning:**

#### **1. Purpose-Built for Infrastructure**

```hcl
# Terraform: Native infrastructure provisioning
resource "proxmox_vm_qemu" "k3s_cluster" {
  count       = 6
  name        = "k3s-node-${count.index + 1}"
  target_node = var.target_nodes[count.index]
  # ... detailed infrastructure config
}
```

**vs**

```yaml
# Ansible: Infrastructure as a side effect
- name: Create VM
  proxmox_kvm:
    name: "k3s-node-{{ item }}"
    node: "{{ target_nodes[item] }}"
    # ... requires more complex loops and state management
```

#### **2. State Management**

| Feature                   | Terraform              | Ansible                   |
| ------------------------- | ---------------------- | ------------------------- |
| **State Tracking**        | ✅ Built-in state file | ❌ No native state        |
| **Drift Detection**       | ✅ Automatic           | ❌ Manual checks required |
| **Change Planning**       | ✅ `terraform plan`    | ❌ No preview             |
| **Rollback**              | ✅ State-based         | ❌ Manual process         |
| **Resource Dependencies** | ✅ Automatic graph     | ❌ Manual ordering        |

#### **3. Infrastructure Lifecycle Management**

**Terraform Workflow:**

```bash
# Complete lifecycle management
terraform init    # Initialize providers
terraform plan    # Preview changes
terraform apply   # Apply changes
terraform destroy # Clean teardown
```

**Ansible Workflow:**

```bash
# Configuration management focus
ansible-playbook provision.yml    # Create resources
ansible-playbook configure.yml    # Configure resources
# No built-in destroy equivalent
```

#### **4. Dependency Management**

```hcl
# Terraform: Automatic dependency resolution
resource "proxmox_vm_qemu" "database" {
  name = "db-server"
  # ... config
}

resource "proxmox_vm_qemu" "web_server" {
  name = "web-server"
  # Automatic dependency - web server waits for database
  depends_on = [proxmox_vm_qemu.database]
}
```

#### **5. Immutable Infrastructure**

```hcl
# Terraform promotes immutable infrastructure
resource "aws_launch_template" "web" {
  name_prefix   = "web-"
  image_id      = var.ami_id
  instance_type = "t3.micro"

  # Change triggers replacement, not modification
  user_data = base64encode(templatefile("${path.module}/userdata.sh", {
    app_version = var.app_version
  }))
}
```

### **When Terraform is Better for Provisioning:**

#### ✅ **Infrastructure Creation**

- **Cloud resources** (VMs, networks, storage, databases)
- **Multi-cloud deployments**
- **Complex resource dependencies**
- **Infrastructure scaling**

#### ✅ **Environment Management**

- **Environment parity** (dev/staging/prod)
- **Disaster recovery**
- **Blue/green deployments**
- **Infrastructure versioning**

#### ✅ **Compliance and Governance**

- **Policy enforcement**
- **Resource tagging**
- **Cost management**
- **Security compliance**

### **When Ansible is Better:**

#### ✅ **Configuration Management**

```yaml
# Ansible excels at configuration
- name: Configure web server
  template:
    src: nginx.conf.j2
    dest: /etc/nginx/nginx.conf
  notify: restart nginx

- name: Install packages
  package:
    name: "{{ item }}"
    state: present
  loop: "{{ required_packages }}"
```

#### ✅ **Application Deployment**

- Software installation and updates
- Service configuration
- Application-specific tasks
- Runtime management

#### ✅ **Existing Infrastructure**

- Managing already-provisioned servers
- Legacy system management
- Ad-hoc administrative tasks

## 📊 Comparison Summary

| Aspect                     | Terraform                   | Ansible                  |
| -------------------------- | --------------------------- | ------------------------ |
| **Primary Purpose**        | Infrastructure Provisioning | Configuration Management |
| **Approach**               | Declarative                 | Procedural               |
| **State Management**       | Built-in state file         | Stateless                |
| **Change Planning**        | `terraform plan`            | No preview               |
| **Learning Curve**         | Moderate                    | Easy                     |
| **Infrastructure Focus**   | Excellent                   | Good                     |
| **Application Deployment** | Limited                     | Excellent                |
| **Multi-cloud**            | Native support              | Plugin-dependent         |
| **Rollback**               | State-based                 | Manual                   |
| **Community**              | Infrastructure-focused      | Broader automation       |

## 🎯 When to Use Terraform

### **Choose Terraform When:**

1. **Building new infrastructure** from scratch
2. **Managing cloud resources** (VMs, networks, storage)
3. **Ensuring environment consistency** across dev/staging/prod
4. **Implementing multi-cloud** strategies
5. **Need infrastructure versioning** and change tracking
6. **Require compliance** and governance controls
7. **Working with complex dependencies** between resources
8. **Planning infrastructure changes** before applying them

### **Use Both Tools Together:**

```bash
# Best practice: Combine both tools
terraform apply    # Provision infrastructure
ansible-playbook configure.yml  # Configure applications
```

**Terraform** provisions the infrastructure, **Ansible** configures it.

## 📋 Best Practices

### **1. State Management**

```hcl
# Use remote state for team collaboration
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "infrastructure/terraform.tfstate"
    region = "us-west-2"
  }
}
```

### **2. Module Organization**

```
modules/
├── networking/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
├── compute/
│   ├── main.tf
│   ├── variables.tf
│   └── outputs.tf
└── security/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

### **3. Environment Separation**

```
environments/
├── dev/
│   ├── main.tf
│   ├── variables.tf
│   └── terraform.tfvars
├── staging/
│   ├── main.tf
│   ├── variables.tf
│   └── terraform.tfvars
└── prod/
    ├── main.tf
    ├── variables.tf
    └── terraform.tfvars
```

### **4. Security Practices**

```hcl
# Mark sensitive variables
variable "api_token" {
  description = "API token for provider"
  type        = string
  sensitive   = true
}

# Use data sources for secrets
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "prod/db/password"
}
```

## 📚 Learning Resources

### **Official Documentation**

- [Terraform Documentation](https://www.terraform.io/docs)
- [Terraform Registry](https://registry.terraform.io/)
- [HashiCorp Learn](https://learn.hashicorp.com/terraform)

### **Community Resources**

- [Terraform Best Practices](https://www.terraform-best-practices.com/)
- [Awesome Terraform](https://github.com/shuaibiyy/awesome-terraform)
- [Terraform AWS Modules](https://github.com/terraform-aws-modules)

### **Books**

- "Terraform: Up & Running" by Yevgeniy Brikman
- "Infrastructure as Code" by Kief Morris
- "Terraform in Action" by Scott Winkler

### **Hands-on Practice**

- [Terraform Cloud](https://cloud.hashicorp.com/products/terraform)
- [Katacoda Terraform Scenarios](https://www.katacoda.com/hashicorp/scenarios/terraform)
- [GitHub Terraform Examples](https://github.com/hashicorp/terraform/tree/main/examples)

---

## 🎯 Key Takeaway

**Terraform excels at infrastructure provisioning** because it was purpose-built for this task. Its declarative approach, state management, and infrastructure-first design make it superior to configuration management tools like Ansible when your primary goal is creating and managing infrastructure resources.

Use **Terraform for the infrastructure layer** and **Ansible for the application layer** to get the best of both worlds.
