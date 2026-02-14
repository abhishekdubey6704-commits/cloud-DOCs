# Terraform Complete Guide - Basic to Advanced

## Table of Contents
1. [Terraform Kya Hai?](#terraform-kya-hai)
2. [Terraform Kaise Kaam Karta Hai?](#terraform-kaise-kaam-karta-hai)
3. [Installation](#installation)
4. [Basic Concepts](#basic-concepts)
5. [Configuration Language (HCL)](#configuration-language-hcl)
6. [Providers](#providers)
7. [Resources](#resources)
8. [Variables](#variables)
9. [Outputs](#outputs)
10. [State Management](#state-management)
11. [Modules](#modules)
12. [Workspaces](#workspaces)
13. [Functions](#functions)
14. [Advanced Topics](#advanced-topics)
15. [Best Practices](#best-practices)
16. [AWS Examples](#aws-examples)
17. [Troubleshooting](#troubleshooting)

---

## Terraform Kya Hai?

Terraform HashiCorp ka **Infrastructure as Code (IaC)** tool hai. Isse aap apni infrastructure ko code mein define kar sakte ho aur automatically create, update, aur delete kar sakte ho.

### Why Terraform?

| Feature | Description |
|---------|-------------|
| **Multi-Cloud** | AWS, Azure, GCP, sab support karta hai |
| **Declarative** | Bolo kya chahiye, Terraform khud kar dega |
| **Version Control** | Code Git mein store karo |
| **State Management** | Infrastructure ka state track karta hai |
| **Modularity** | Reusable modules banao |
| **Plan Before Apply** | Changes preview dekho apply se pehle |

### IaC Benefits

```
+-----------------------------------------------+
|              Without IaC                       |
+-----------------------------------------------+
|  Manual clicks → Inconsistent → Error prone   |
|  No versioning → Hard to replicate            |
|  Time consuming → Difficult to audit          |
+-----------------------------------------------+

+-----------------------------------------------+
|              With Terraform                    |
+-----------------------------------------------+
|  Code → Consistent → Repeatable              |
|  Git versioned → Easy to replicate            |
|  Fast → Auditable → Self-documenting         |
+-----------------------------------------------+
```

### Terraform vs Other IaC Tools

| Tool | Type | Cloud Support | Language |
|------|------|---------------|----------|
| **Terraform** | Declarative | Multi-cloud | HCL |
| **CloudFormation** | Declarative | AWS only | YAML/JSON |
| **Pulumi** | Imperative | Multi-cloud | Python/JS/Go |
| **Ansible** | Config Management | Multi-cloud | YAML |
| **ARM Templates** | Declarative | Azure only | JSON |

---

## Terraform Kaise Kaam Karta Hai?

### Terraform Workflow

```
+--------+     +--------+     +--------+     +---------+
|  Write | --> |  Init  | --> |  Plan  | --> |  Apply  |
|  Code  |     |        |     |        |     |         |
+--------+     +--------+     +--------+     +---------+
    |                             |               |
    |                             v               v
    |                       +------------+  +----------+
    |                       | Preview    |  | Create/  |
    |                       | Changes    |  | Update   |
    |                       +------------+  +----------+
    v                                             |
+--------+                                        v
| .tf    |                                 +------------+
| files  |                                 | State File |
+--------+                                 | (tfstate)  |
                                           +------------+
```

### Core Commands

```bash
terraform init      # Initialize directory, download providers
terraform plan      # Preview changes (dry run)
terraform apply     # Create/update infrastructure
terraform destroy   # Delete all resources
```

### How Terraform Works Internally

```
+------------------------------------------------------------------+
|                     Your Terraform Code                           |
|              (main.tf, variables.tf, etc.)                        |
+------------------------------------------------------------------+
                              |
                              v
+------------------------------------------------------------------+
|                     Terraform Core                                |
|  - Parse configuration files                                      |
|  - Build resource dependency graph                                |
|  - Compare desired state vs current state                         |
+------------------------------------------------------------------+
                    |                   |
                    v                   v
+------------------+       +------------------------+
|   State File     |       |   Provider Plugins     |
| (terraform.tfstate)      | (AWS, Azure, GCP, etc.)|
+------------------+       +------------------------+
                                   |
                                   v
+------------------------------------------------------------------+
|                     Cloud Provider APIs                           |
|           (AWS API, Azure API, GCP API, etc.)                    |
+------------------------------------------------------------------+
```

---

## Installation

### Windows

```powershell
# Chocolatey se
choco install terraform

# Ya Scoop se
scoop install terraform

# Manual download
# https://developer.hashicorp.com/terraform/downloads

# Verify
terraform --version
```

### Linux

```bash
# HashiCorp repository add karo
wget -O- https://apt.releases.hashicorp.com/gpg | sudo gpg --dearmor -o /usr/share/keyrings/hashicorp-archive-keyring.gpg
echo "deb [signed-by=/usr/share/keyrings/hashicorp-archive-keyring.gpg] https://apt.releases.hashicorp.com $(lsb_release -cs) main" | sudo tee /etc/apt/sources.list.d/hashicorp.list

# Install karo
sudo apt update && sudo apt install terraform

# Verify
terraform --version
```

### macOS

```bash
# Homebrew se
brew tap hashicorp/tap
brew install hashicorp/tap/terraform

# Verify
terraform --version
```

### AWS CLI Configure Karo

```bash
# AWS CLI install karo
# https://aws.amazon.com/cli/

# Configure karo
aws configure
# AWS Access Key ID: AKIAXXXXXXXX
# AWS Secret Access Key: XXXXXXXX
# Default region name: ap-south-1
# Default output format: json

# Verify
aws sts get-caller-identity
```

---

## Basic Concepts

### File Structure

```
project/
├── main.tf           # Main configuration
├── variables.tf      # Variable definitions
├── outputs.tf        # Output values
├── providers.tf      # Provider configuration
├── terraform.tfvars  # Variable values
├── versions.tf       # Version constraints
├── .terraform/       # Providers (auto-generated)
├── terraform.tfstate # State file (auto-generated)
└── .terraform.lock.hcl # Lock file (auto-generated)
```

### Basic Example

```hcl
# providers.tf - Provider configure karo
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
  }
  required_version = ">= 1.0"
}

provider "aws" {
  region = "ap-south-1"
}

# main.tf - Resources define karo
resource "aws_instance" "web" {
  ami           = "ami-0c55b159cbfafe1f0"
  instance_type = "t2.micro"

  tags = {
    Name = "HelloWorld"
  }
}

# outputs.tf - Outputs define karo
output "instance_public_ip" {
  value = aws_instance.web.public_ip
}
```

### Commands Flow

```bash
# 1. Initialize - Providers download karo
terraform init

# 2. Format - Code format karo
terraform fmt

# 3. Validate - Syntax check karo
terraform validate

# 4. Plan - Changes preview karo
terraform plan

# 5. Apply - Resources create karo
terraform apply

# 6. Show - Current state dekho
terraform show

# 7. Destroy - Resources delete karo
terraform destroy
```

---

## Configuration Language (HCL)

### HCL Syntax

```hcl
# Comments
# Single line comment
/* Multi-line
   comment */

# Blocks
resource "aws_instance" "example" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
}

# Arguments
argument_name = "value"

# Expressions
count = var.enabled ? 1 : 0
```

### Data Types

```hcl
# String
name = "hello"

# Number
count = 5

# Boolean
enabled = true

# List
ports = [80, 443, 8080]

# Map
tags = {
  Name        = "web-server"
  Environment = "production"
}

# Object
user = {
  name = "John"
  age  = 30
}

# Tuple
values = ["string", 123, true]

# Set
unique_ports = toset([80, 443, 80])  # [80, 443]

# Null
optional_value = null
```

### String Interpolation

```hcl
# Variable interpolation
name = "Server-${var.environment}"

# Resource reference
subnet_id = aws_subnet.main.id

# Function call
timestamp = timestamp()

# Conditional
name = var.create ? "created" : "not-created"

# Heredoc (multi-line strings)
description = <<-EOT
  This is a multi-line
  description that spans
  multiple lines.
EOT
```

### Operators

```hcl
# Arithmetic
a = 1 + 2    # 3
b = 5 - 2    # 3
c = 2 * 3    # 6
d = 10 / 3   # 3.33
e = 10 % 3   # 1

# Comparison
equal     = 1 == 1    # true
not_equal = 1 != 2    # true
less_than = 1 < 2     # true
greater   = 2 > 1     # true
lte       = 1 <= 1    # true
gte       = 2 >= 1    # true

# Logical
and_op = true && false  # false
or_op  = true || false  # true
not_op = !true          # false

# Conditional (ternary)
result = var.enabled ? "yes" : "no"
```

---

## Providers

Providers plugins hain jo specific APIs se communicate karte hain.

### Provider Configuration

```hcl
# versions.tf
terraform {
  required_version = ">= 1.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    azurerm = {
      source  = "hashicorp/azurerm"
      version = "~> 3.0"
    }
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

# providers.tf
provider "aws" {
  region = "ap-south-1"
  
  # Optional - Profile use karo
  profile = "my-profile"
  
  # Optional - Default tags
  default_tags {
    tags = {
      Environment = "Production"
      ManagedBy   = "Terraform"
    }
  }
}
```

### Multiple Provider Configurations

```hcl
# Default AWS provider
provider "aws" {
  region = "ap-south-1"
}

# Alternative provider (different region)
provider "aws" {
  alias  = "mumbai"
  region = "ap-south-1"
}

provider "aws" {
  alias  = "singapore"
  region = "ap-southeast-1"
}

# Use alias in resource
resource "aws_instance" "mumbai_server" {
  provider = aws.mumbai
  # ...
}

resource "aws_instance" "singapore_server" {
  provider = aws.singapore
  # ...
}
```

### Provider Authentication

```hcl
# AWS - Environment variables (recommended)
# export AWS_ACCESS_KEY_ID="your-access-key"
# export AWS_SECRET_ACCESS_KEY="your-secret-key"
# export AWS_REGION="ap-south-1"

# AWS - Shared credentials file
provider "aws" {
  region                   = "ap-south-1"
  shared_credentials_files = ["~/.aws/credentials"]
  profile                  = "my-profile"
}

# AWS - IAM Role (for EC2/ECS)
provider "aws" {
  region = "ap-south-1"
  assume_role {
    role_arn = "arn:aws:iam::123456789012:role/TerraformRole"
  }
}
```

### Version Constraints

```hcl
# Exact version
version = "5.0.0"

# Minimum version
version = ">= 5.0.0"

# Maximum version
version = "<= 5.0.0"

# Range
version = ">= 5.0.0, < 6.0.0"

# Pessimistic constraint (recommended)
version = "~> 5.0"     # >= 5.0, < 6.0
version = "~> 5.0.0"   # >= 5.0.0, < 5.1.0
```

---

## Resources

Resources actual infrastructure components hain.

### Resource Syntax

```hcl
resource "<provider>_<type>" "<name>" {
  argument1 = "value1"
  argument2 = "value2"
  
  nested_block {
    key = "value"
  }
}
```

### AWS Resources Examples

```hcl
# EC2 Instance
resource "aws_instance" "web" {
  ami                    = "ami-0c55b159cbfafe1f0"
  instance_type          = "t2.micro"
  key_name               = "my-key"
  vpc_security_group_ids = [aws_security_group.web_sg.id]
  subnet_id              = aws_subnet.public.id

  root_block_device {
    volume_size = 20
    volume_type = "gp3"
  }

  tags = {
    Name = "Web Server"
  }
}

# Security Group
resource "aws_security_group" "web_sg" {
  name        = "web-sg"
  description = "Allow HTTP and SSH"
  vpc_id      = aws_vpc.main.id

  ingress {
    from_port   = 80
    to_port     = 80
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  ingress {
    from_port   = 22
    to_port     = 22
    protocol    = "tcp"
    cidr_blocks = ["0.0.0.0/0"]
  }

  egress {
    from_port   = 0
    to_port     = 0
    protocol    = "-1"
    cidr_blocks = ["0.0.0.0/0"]
  }
}

# S3 Bucket
resource "aws_s3_bucket" "data" {
  bucket = "my-unique-bucket-name-12345"

  tags = {
    Name = "Data Bucket"
  }
}

resource "aws_s3_bucket_versioning" "data" {
  bucket = aws_s3_bucket.data.id
  versioning_configuration {
    status = "Enabled"
  }
}

# RDS Instance
resource "aws_db_instance" "postgres" {
  identifier           = "mydb"
  engine               = "postgres"
  engine_version       = "15"
  instance_class       = "db.t3.micro"
  allocated_storage    = 20
  storage_type         = "gp2"
  db_name              = "myapp"
  username             = "admin"
  password             = var.db_password
  parameter_group_name = "default.postgres15"
  skip_final_snapshot  = true

  vpc_security_group_ids = [aws_security_group.db_sg.id]
  db_subnet_group_name   = aws_db_subnet_group.main.name
}
```

### Resource Dependencies

```hcl
# Implicit dependency (automatic)
resource "aws_subnet" "public" {
  vpc_id = aws_vpc.main.id  # Depends on VPC
}

# Explicit dependency
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"
  
  depends_on = [
    aws_db_instance.postgres  # Wait for DB first
  ]
}
```

### Resource Meta-Arguments

```hcl
# count - Multiple same resources
resource "aws_instance" "web" {
  count         = 3
  ami           = "ami-12345678"
  instance_type = "t2.micro"

  tags = {
    Name = "web-${count.index}"
  }
}

# for_each - Map/Set se resources
resource "aws_instance" "servers" {
  for_each      = toset(["web", "api", "db"])
  ami           = "ami-12345678"
  instance_type = "t2.micro"

  tags = {
    Name = each.value
  }
}

# for_each with map
variable "instances" {
  default = {
    web = "t2.micro"
    api = "t2.small"
    db  = "t2.medium"
  }
}

resource "aws_instance" "servers" {
  for_each      = var.instances
  ami           = "ami-12345678"
  instance_type = each.value

  tags = {
    Name = each.key
  }
}

# lifecycle - Resource behavior control
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"

  lifecycle {
    create_before_destroy = true  # Create new before deleting old
    prevent_destroy       = true  # Prevent accidental deletion
    ignore_changes        = [tags]  # Ignore changes to specific attributes
    
    # Replace when certain conditions met
    replace_triggered_by = [
      aws_security_group.web_sg.id
    ]
  }
}
```

### Data Sources

Data sources existing resources read karte hain (create nahi karte).

```hcl
# Get latest Amazon Linux AMI
data "aws_ami" "amazon_linux" {
  most_recent = true
  owners      = ["amazon"]

  filter {
    name   = "name"
    values = ["amzn2-ami-hvm-*-x86_64-gp2"]
  }
}

# Get current AWS region
data "aws_region" "current" {}

# Get current AWS account
data "aws_caller_identity" "current" {}

# Get availability zones
data "aws_availability_zones" "available" {
  state = "available"
}

# Get existing VPC
data "aws_vpc" "existing" {
  id = "vpc-12345678"
}

# Use data sources
resource "aws_instance" "web" {
  ami           = data.aws_ami.amazon_linux.id
  instance_type = "t2.micro"

  tags = {
    Region = data.aws_region.current.name
  }
}
```

---

## Variables

### Variable Declaration

```hcl
# variables.tf

# Simple variable
variable "region" {
  description = "AWS region"
  type        = string
  default     = "ap-south-1"
}

# Variable without default (required)
variable "db_password" {
  description = "Database password"
  type        = string
  sensitive   = true  # Hide in output
}

# Number variable
variable "instance_count" {
  description = "Number of instances"
  type        = number
  default     = 2
}

# Boolean variable
variable "enable_monitoring" {
  description = "Enable monitoring"
  type        = bool
  default     = true
}

# List variable
variable "allowed_ports" {
  description = "Allowed ports"
  type        = list(number)
  default     = [80, 443, 8080]
}

# Map variable
variable "instance_types" {
  description = "Instance types per environment"
  type        = map(string)
  default = {
    dev  = "t2.micro"
    prod = "t2.large"
  }
}

# Object variable
variable "database_config" {
  description = "Database configuration"
  type = object({
    engine         = string
    instance_class = string
    storage        = number
    multi_az       = bool
  })
  default = {
    engine         = "postgres"
    instance_class = "db.t3.micro"
    storage        = 20
    multi_az       = false
  }
}

# Validation
variable "environment" {
  description = "Environment name"
  type        = string
  
  validation {
    condition     = contains(["dev", "staging", "prod"], var.environment)
    error_message = "Environment must be dev, staging, or prod."
  }
}

# Nullable
variable "optional_tag" {
  type     = string
  default  = null
  nullable = true
}
```

### Using Variables

```hcl
# main.tf
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = var.instance_types[var.environment]
  count         = var.instance_count

  tags = {
    Name        = "web-${var.environment}"
    Environment = var.environment
  }
}

resource "aws_db_instance" "main" {
  engine         = var.database_config.engine
  instance_class = var.database_config.instance_class
  allocated_storage = var.database_config.storage
  multi_az       = var.database_config.multi_az
}
```

### Variable Values Set Karna

```hcl
# 1. terraform.tfvars (automatic)
region         = "ap-south-1"
environment    = "dev"
instance_count = 3

# 2. *.auto.tfvars (automatic)
# production.auto.tfvars

# 3. Command line
terraform apply -var="region=us-east-1" -var="environment=prod"

# 4. Variable file
terraform apply -var-file="production.tfvars"

# 5. Environment variables
export TF_VAR_region="ap-south-1"
export TF_VAR_db_password="secret123"
```

### Variable Precedence (Low to High)

```
1. Default values in variable definition
2. terraform.tfvars file
3. *.auto.tfvars files (alphabetical order)
4. -var-file flag
5. -var flag
6. TF_VAR_* environment variables
```

### Local Values

```hcl
# locals.tf
locals {
  # Simple value
  project_name = "my-project"
  
  # Computed value
  full_name = "${var.environment}-${local.project_name}"
  
  # Common tags
  common_tags = {
    Environment = var.environment
    Project     = local.project_name
    ManagedBy   = "Terraform"
    CreatedAt   = timestamp()
  }
  
  # Conditional
  instance_type = var.environment == "prod" ? "t2.large" : "t2.micro"
  
  # Complex calculation
  subnet_cidrs = [for i in range(3) : cidrsubnet(var.vpc_cidr, 8, i)]
}

# Usage
resource "aws_instance" "web" {
  instance_type = local.instance_type
  
  tags = merge(local.common_tags, {
    Name = local.full_name
  })
}
```

---

## Outputs

```hcl
# outputs.tf

# Simple output
output "instance_id" {
  description = "EC2 Instance ID"
  value       = aws_instance.web.id
}

# Multiple values
output "instance_public_ips" {
  description = "Public IPs of all instances"
  value       = aws_instance.web[*].public_ip
}

# Sensitive output
output "db_password" {
  description = "Database password"
  value       = aws_db_instance.main.password
  sensitive   = true
}

# Conditional output
output "load_balancer_dns" {
  description = "Load balancer DNS name"
  value       = var.create_lb ? aws_lb.main[0].dns_name : null
}

# Complex output
output "instance_details" {
  description = "Instance details"
  value = {
    id         = aws_instance.web.id
    public_ip  = aws_instance.web.public_ip
    private_ip = aws_instance.web.private_ip
  }
}

# Output from for_each
output "server_ips" {
  value = {
    for name, instance in aws_instance.servers : name => instance.public_ip
  }
}
```

### View Outputs

```bash
# Show all outputs
terraform output

# Show specific output
terraform output instance_id

# JSON format
terraform output -json

# Raw value (no quotes)
terraform output -raw instance_id
```

---

## State Management

State file infrastructure ka current state track karta hai.

### State Commands

```bash
# State list karo
terraform state list

# Specific resource details
terraform state show aws_instance.web

# Resource ko state se remove karo (import undo)
terraform state rm aws_instance.web

# Resource rename karo
terraform state mv aws_instance.web aws_instance.new_web

# State pull karo (remote se local)
terraform state pull > backup.tfstate

# State push karo (local se remote)
terraform state push backup.tfstate

# Import existing resource
terraform import aws_instance.web i-1234567890abcdef0
```

### Remote State (Backend)

Production mein state file remote store karo.

```hcl
# backend.tf

# S3 Backend (recommended for AWS)
terraform {
  backend "s3" {
    bucket         = "my-terraform-state-bucket"
    key            = "prod/terraform.tfstate"
    region         = "ap-south-1"
    encrypt        = true
    dynamodb_table = "terraform-locks"  # For state locking
  }
}

# Create S3 bucket and DynamoDB table first
resource "aws_s3_bucket" "terraform_state" {
  bucket = "my-terraform-state-bucket"
}

resource "aws_s3_bucket_versioning" "terraform_state" {
  bucket = aws_s3_bucket.terraform_state.id
  versioning_configuration {
    status = "Enabled"
  }
}

resource "aws_dynamodb_table" "terraform_locks" {
  name         = "terraform-locks"
  billing_mode = "PAY_PER_REQUEST"
  hash_key     = "LockID"

  attribute {
    name = "LockID"
    type = "S"
  }
}
```

### Remote State Data Source

```hcl
# Read state from another Terraform project
data "terraform_remote_state" "network" {
  backend = "s3"
  config = {
    bucket = "my-terraform-state-bucket"
    key    = "network/terraform.tfstate"
    region = "ap-south-1"
  }
}

# Use values from remote state
resource "aws_instance" "web" {
  subnet_id = data.terraform_remote_state.network.outputs.public_subnet_ids[0]
}
```

---

## Modules

Modules reusable infrastructure components hain.

### Module Structure

```
modules/
├── vpc/
│   ├── main.tf
│   ├── variables.tf
│   ├── outputs.tf
│   └── README.md
└── ec2/
    ├── main.tf
    ├── variables.tf
    └── outputs.tf
```

### Creating a Module

```hcl
# modules/vpc/variables.tf
variable "vpc_cidr" {
  description = "VPC CIDR block"
  type        = string
}

variable "public_subnets" {
  description = "Public subnet CIDRs"
  type        = list(string)
}

variable "environment" {
  description = "Environment name"
  type        = string
}

# modules/vpc/main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.environment}-vpc"
    Environment = var.environment
  }
}

resource "aws_subnet" "public" {
  count                   = length(var.public_subnets)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = var.public_subnets[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.environment}-public-${count.index + 1}"
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.environment}-igw"
  }
}

# modules/vpc/outputs.tf
output "vpc_id" {
  description = "VPC ID"
  value       = aws_vpc.main.id
}

output "public_subnet_ids" {
  description = "Public subnet IDs"
  value       = aws_subnet.public[*].id
}
```

### Using a Module

```hcl
# main.tf

# Local module
module "vpc" {
  source = "./modules/vpc"

  vpc_cidr       = "10.0.0.0/16"
  public_subnets = ["10.0.1.0/24", "10.0.2.0/24"]
  environment    = "prod"
}

# Use module outputs
resource "aws_instance" "web" {
  subnet_id = module.vpc.public_subnet_ids[0]
}

# Terraform Registry module
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"

  name = "my-vpc"
  cidr = "10.0.0.0/16"

  azs             = ["ap-south-1a", "ap-south-1b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.10.0/24", "10.0.20.0/24"]

  enable_nat_gateway = true
  single_nat_gateway = true
}

# GitHub module
module "security" {
  source = "github.com/user/terraform-aws-security?ref=v1.0.0"
}

# S3 module
module "config" {
  source = "s3::https://s3-ap-south-1.amazonaws.com/bucket/modules/config.zip"
}
```

### Module Best Practices

```hcl
# versions.tf - Specify required versions
terraform {
  required_version = ">= 1.0"
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0"
    }
  }
}

# Pass providers explicitly
module "vpc" {
  source = "./modules/vpc"
  providers = {
    aws = aws.mumbai
  }
}

# Module count/for_each
module "instances" {
  source   = "./modules/ec2"
  for_each = toset(["web", "api", "worker"])

  name = each.value
}
```

---

## Workspaces

Workspaces same configuration ke multiple environments manage karte hain.

```bash
# Current workspace
terraform workspace show

# List workspaces
terraform workspace list

# Create workspace
terraform workspace new dev
terraform workspace new staging
terraform workspace new prod

# Switch workspace
terraform workspace select prod

# Delete workspace
terraform workspace delete dev
```

### Using Workspaces in Configuration

```hcl
# Environment-specific configuration
locals {
  environment = terraform.workspace

  instance_types = {
    dev     = "t2.micro"
    staging = "t2.small"
    prod    = "t2.large"
  }

  instance_counts = {
    dev     = 1
    staging = 2
    prod    = 3
  }
}

resource "aws_instance" "web" {
  count         = local.instance_counts[local.environment]
  instance_type = local.instance_types[local.environment]

  tags = {
    Environment = local.environment
  }
}

# State file per workspace with S3 backend
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "terraform.tfstate"  # Will be prefixed with workspace
    region         = "ap-south-1"
    workspace_key_prefix = "env"  # env/dev/terraform.tfstate, etc.
  }
}
```

---

## Functions

### String Functions

```hcl
# format - Printf style formatting
format("Hello, %s!", "World")  # "Hello, World!"
format("Instance %02d", 5)     # "Instance 05"

# join - List to string
join(", ", ["a", "b", "c"])    # "a, b, c"
join("-", ["prod", "web", "01"]) # "prod-web-01"

# split - String to list
split(",", "a,b,c")            # ["a", "b", "c"]

# lower/upper
lower("HELLO")                  # "hello"
upper("hello")                  # "HELLO"

# replace
replace("hello-world", "-", "_") # "hello_world"

# regex/regexall
regex("[a-z]+", "hello123")    # "hello"
regexall("[0-9]+", "a1b2c3")   # ["1", "2", "3"]

# substr
substr("hello", 0, 3)          # "hel"

# trim/trimprefix/trimsuffix
trim("  hello  ", " ")         # "hello"
trimprefix("helloworld", "hello") # "world"
trimsuffix("helloworld", "world") # "hello"
```

### Numeric Functions

```hcl
# min/max
min(1, 2, 3)                   # 1
max(1, 2, 3)                   # 3

# abs
abs(-10)                       # 10

# ceil/floor
ceil(4.3)                      # 5
floor(4.9)                     # 4

# signum
signum(-10)                    # -1
signum(0)                      # 0
signum(10)                     # 1
```

### Collection Functions

```hcl
# length
length([1, 2, 3])              # 3
length("hello")                # 5

# element
element(["a", "b", "c"], 1)    # "b"

# concat
concat([1, 2], [3, 4])         # [1, 2, 3, 4]

# flatten
flatten([[1, 2], [3, 4]])      # [1, 2, 3, 4]

# keys/values
keys({a = 1, b = 2})           # ["a", "b"]
values({a = 1, b = 2})         # [1, 2]

# lookup
lookup({a = 1}, "a", 0)        # 1
lookup({a = 1}, "b", 0)        # 0

# merge
merge({a = 1}, {b = 2})        # {a = 1, b = 2}

# contains
contains(["a", "b"], "a")      # true

# distinct
distinct(["a", "b", "a"])      # ["a", "b"]

# sort
sort(["c", "a", "b"])          # ["a", "b", "c"]

# reverse
reverse([1, 2, 3])             # [3, 2, 1]

# slice
slice(["a", "b", "c"], 0, 2)   # ["a", "b"]

# range
range(3)                       # [0, 1, 2]
range(1, 5)                    # [1, 2, 3, 4]

# zipmap
zipmap(["a", "b"], [1, 2])     # {a = 1, b = 2}
```

### Type Conversion Functions

```hcl
# tostring/tonumber/tobool
tostring(123)                  # "123"
tonumber("123")                # 123
tobool("true")                 # true

# tolist/toset/tomap
tolist(["a", "b"])             # ["a", "b"]
toset(["a", "b", "a"])         # ["a", "b"]
tomap({a = 1})                 # {a = 1}
```

### Encoding Functions

```hcl
# jsonencode/jsondecode
jsonencode({a = 1, b = "two"}) # "{\"a\":1,\"b\":\"two\"}"
jsondecode("{\"a\":1}")        # {a = 1}

# yamlencode/yamldecode
yamlencode({a = 1})            # "a: 1\n"

# base64encode/base64decode
base64encode("hello")          # "aGVsbG8="
base64decode("aGVsbG8=")       # "hello"

# urlencode
urlencode("hello world")       # "hello%20world"
```

### IP Network Functions

```hcl
# cidrsubnet
cidrsubnet("10.0.0.0/16", 8, 1)   # "10.0.1.0/24"
cidrsubnet("10.0.0.0/16", 8, 2)   # "10.0.2.0/24"

# cidrhost
cidrhost("10.0.1.0/24", 5)        # "10.0.1.5"

# cidrnetmask
cidrnetmask("10.0.0.0/16")        # "255.255.0.0"
```

### For Expressions

```hcl
# List transformation
[for s in ["a", "b", "c"] : upper(s)]
# ["A", "B", "C"]

# Map transformation
{for k, v in {a = 1, b = 2} : k => v * 2}
# {a = 2, b = 4}

# List to map
{for s in ["a", "b", "c"] : s => upper(s)}
# {a = "A", b = "B", c = "C"}

# Filtering
[for s in ["a", "b", "c", "d"] : upper(s) if s != "c"]
# ["A", "B", "D"]

# Complex example
variable "users" {
  default = [
    { name = "john", role = "admin" },
    { name = "jane", role = "user" },
  ]
}

output "admin_users" {
  value = [for u in var.users : u.name if u.role == "admin"]
}
# ["john"]
```

### Dynamic Blocks

```hcl
variable "ingress_rules" {
  default = [
    { port = 80, cidr = "0.0.0.0/0" },
    { port = 443, cidr = "0.0.0.0/0" },
    { port = 22, cidr = "10.0.0.0/8" },
  ]
}

resource "aws_security_group" "example" {
  name = "example"

  dynamic "ingress" {
    for_each = var.ingress_rules
    content {
      from_port   = ingress.value.port
      to_port     = ingress.value.port
      protocol    = "tcp"
      cidr_blocks = [ingress.value.cidr]
    }
  }
}
```

---

## Advanced Topics

### Provisioners

```hcl
resource "aws_instance" "web" {
  ami           = "ami-12345678"
  instance_type = "t2.micro"

  # Copy file to instance
  provisioner "file" {
    source      = "app.tar.gz"
    destination = "/tmp/app.tar.gz"

    connection {
      type        = "ssh"
      user        = "ec2-user"
      private_key = file("~/.ssh/id_rsa")
      host        = self.public_ip
    }
  }

  # Remote commands
  provisioner "remote-exec" {
    inline = [
      "sudo yum update -y",
      "sudo yum install -y httpd",
      "sudo systemctl start httpd",
    ]

    connection {
      type        = "ssh"
      user        = "ec2-user"
      private_key = file("~/.ssh/id_rsa")
      host        = self.public_ip
    }
  }

  # Local commands
  provisioner "local-exec" {
    command = "echo ${self.private_ip} >> private_ips.txt"
  }

  # On destroy
  provisioner "local-exec" {
    when    = destroy
    command = "echo 'Destroyed ${self.id}' >> destroyed.txt"
  }
}
```

### Terraform Cloud/Enterprise

```hcl
terraform {
  cloud {
    organization = "my-org"

    workspaces {
      name = "my-workspace"
    }
  }
}
```

### Sensitive Data Management

```hcl
# Mark variable as sensitive
variable "db_password" {
  type      = string
  sensitive = true
}

# Mark output as sensitive
output "db_connection_string" {
  value     = "postgresql://admin:${var.db_password}@${aws_db_instance.main.endpoint}/mydb"
  sensitive = true
}

# AWS Secrets Manager
data "aws_secretsmanager_secret_version" "db_password" {
  secret_id = "my-db-password"
}

resource "aws_db_instance" "main" {
  password = jsondecode(data.aws_secretsmanager_secret_version.db_password.secret_string)["password"]
}
```

### Import Existing Resources

```bash
# Import syntax
terraform import <resource_type>.<resource_name> <resource_id>

# Examples
terraform import aws_instance.web i-1234567890abcdef0
terraform import aws_s3_bucket.bucket my-bucket-name
terraform import aws_vpc.main vpc-12345678

# Import with address (for modules)
terraform import module.vpc.aws_vpc.main vpc-12345678
```

### Import Block (Terraform 1.5+)

```hcl
# Import block - declarative import
import {
  to = aws_instance.web
  id = "i-1234567890abcdef0"
}

resource "aws_instance" "web" {
  # Configuration will be generated
}

# Generate configuration
terraform plan -generate-config-out=generated.tf
```

### Moved Block (Refactoring)

```hcl
# Rename resource without recreating
moved {
  from = aws_instance.web
  to   = aws_instance.web_server
}

# Move into module
moved {
  from = aws_instance.web
  to   = module.compute.aws_instance.web
}
```

### Custom Conditions

```hcl
# Precondition
resource "aws_instance" "web" {
  instance_type = var.instance_type

  lifecycle {
    precondition {
      condition     = can(regex("^t[23]\\.", var.instance_type))
      error_message = "Instance type must be t2 or t3 series."
    }
  }
}

# Postcondition
data "aws_ami" "ubuntu" {
  most_recent = true
  owners      = ["099720109477"]

  lifecycle {
    postcondition {
      condition     = self.architecture == "x86_64"
      error_message = "AMI must be x86_64 architecture."
    }
  }
}

# Check block (validation)
check "website_health" {
  data "http" "website" {
    url = "https://example.com/health"
  }

  assert {
    condition     = data.http.website.status_code == 200
    error_message = "Website is not healthy!"
  }
}
```

---

## Best Practices

### Code Organization

```
project/
├── environments/
│   ├── dev/
│   │   ├── main.tf
│   │   ├── variables.tf
│   │   ├── terraform.tfvars
│   │   └── backend.tf
│   ├── staging/
│   └── prod/
├── modules/
│   ├── vpc/
│   ├── ec2/
│   ├── rds/
│   └── s3/
└── README.md
```

### Naming Conventions

```hcl
# Resources - snake_case
resource "aws_instance" "web_server" {}
resource "aws_s3_bucket" "app_logs" {}

# Variables - snake_case
variable "instance_count" {}
variable "vpc_cidr_block" {}

# Outputs - snake_case
output "instance_public_ip" {}

# Locals - snake_case
locals {
  common_tags = {}
}

# Modules - hyphen-case for folders
# modules/web-server/
```

### Variable Best Practices

```hcl
# Always include description
variable "environment" {
  description = "Deployment environment (dev, staging, prod)"
  type        = string
}

# Use validation
variable "instance_type" {
  type = string
  validation {
    condition     = can(regex("^t[23]\\.", var.instance_type))
    error_message = "Must be t2 or t3 instance type."
  }
}

# Group related variables in objects
variable "database" {
  type = object({
    engine   = string
    size     = string
    multi_az = bool
  })
}
```

### Security Best Practices

```hcl
# 1. Never hardcode secrets
# BAD
password = "secretpassword123"

# GOOD - Use variables
password = var.db_password

# BETTER - Use AWS Secrets Manager
data "aws_secretsmanager_secret_version" "db" {
  secret_id = "my-db-password"
}

# 2. Encrypt state file
terraform {
  backend "s3" {
    encrypt = true
  }
}

# 3. Use IAM roles instead of keys
provider "aws" {
  # Let EC2/ECS use IAM role, no hardcoded keys
}

# 4. Minimize provider permissions
# Use least privilege IAM policies

# 5. Enable state locking
terraform {
  backend "s3" {
    dynamodb_table = "terraform-locks"
  }
}
```

### Performance Tips

```bash
# 1. Target specific resources
terraform plan -target=aws_instance.web
terraform apply -target=module.vpc

# 2. Use parallelism
terraform apply -parallelism=20

# 3. Minimize state queries
terraform plan -refresh=false  # Skip refresh (use cautiously)

# 4. Use -compact-warnings
terraform plan -compact-warnings
```

### Documentation

```hcl
# README.md for every module
# Document variables with descriptions
# Use terraform-docs to generate documentation

# Install terraform-docs
# https://terraform-docs.io/

# Generate docs
terraform-docs markdown . > README.md
```

---

## AWS Examples

### Complete VPC Setup

```hcl
# variables.tf
variable "vpc_cidr" {
  default = "10.0.0.0/16"
}

variable "availability_zones" {
  default = ["ap-south-1a", "ap-south-1b"]
}

variable "environment" {
  default = "prod"
}

# main.tf
resource "aws_vpc" "main" {
  cidr_block           = var.vpc_cidr
  enable_dns_hostnames = true
  enable_dns_support   = true

  tags = {
    Name        = "${var.environment}-vpc"
    Environment = var.environment
  }
}

resource "aws_internet_gateway" "main" {
  vpc_id = aws_vpc.main.id

  tags = {
    Name = "${var.environment}-igw"
  }
}

resource "aws_subnet" "public" {
  count                   = length(var.availability_zones)
  vpc_id                  = aws_vpc.main.id
  cidr_block              = cidrsubnet(var.vpc_cidr, 8, count.index)
  availability_zone       = var.availability_zones[count.index]
  map_public_ip_on_launch = true

  tags = {
    Name = "${var.environment}-public-${count.index + 1}"
    Type = "Public"
  }
}

resource "aws_subnet" "private" {
  count             = length(var.availability_zones)
  vpc_id            = aws_vpc.main.id
  cidr_block        = cidrsubnet(var.vpc_cidr, 8, count.index + 10)
  availability_zone = var.availability_zones[count.index]

  tags = {
    Name = "${var.environment}-private-${count.index + 1}"
    Type = "Private"
  }
}

resource "aws_eip" "nat" {
  domain = "vpc"
  
  tags = {
    Name = "${var.environment}-nat-eip"
  }
}

resource "aws_nat_gateway" "main" {
  allocation_id = aws_eip.nat.id
  subnet_id     = aws_subnet.public[0].id

  tags = {
    Name = "${var.environment}-nat"
  }
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.main.id
  }

  tags = {
    Name = "${var.environment}-public-rt"
  }
}

resource "aws_route_table" "private" {
  vpc_id = aws_vpc.main.id

  route {
    cidr_block     = "0.0.0.0/0"
    nat_gateway_id = aws_nat_gateway.main.id
  }

  tags = {
    Name = "${var.environment}-private-rt"
  }
}

resource "aws_route_table_association" "public" {
  count          = length(var.availability_zones)
  subnet_id      = aws_subnet.public[count.index].id
  route_table_id = aws_route_table.public.id
}

resource "aws_route_table_association" "private" {
  count          = length(var.availability_zones)
  subnet_id      = aws_subnet.private[count.index].id
  route_table_id = aws_route_table.private.id
}

# outputs.tf
output "vpc_id" {
  value = aws_vpc.main.id
}

output "public_subnet_ids" {
  value = aws_subnet.public[*].id
}

output "private_subnet_ids" {
  value = aws_subnet.private[*].id
}
```

### EC2 with Auto Scaling

```hcl
# Launch Template
resource "aws_launch_template" "web" {
  name_prefix   = "web-"
  image_id      = data.aws_ami.amazon_linux.id
  instance_type = "t3.micro"
  key_name      = "my-key"

  network_interfaces {
    associate_public_ip_address = true
    security_groups             = [aws_security_group.web.id]
  }

  user_data = base64encode(<<-EOF
    #!/bin/bash
    yum update -y
    yum install -y httpd
    systemctl start httpd
    systemctl enable httpd
    echo "<h1>Hello from $(hostname)</h1>" > /var/www/html/index.html
  EOF
  )

  tag_specifications {
    resource_type = "instance"
    tags = {
      Name = "web-server"
    }
  }

  lifecycle {
    create_before_destroy = true
  }
}

# Auto Scaling Group
resource "aws_autoscaling_group" "web" {
  name                = "web-asg"
  desired_capacity    = 2
  max_size            = 4
  min_size            = 1
  vpc_zone_identifier = aws_subnet.public[*].id
  target_group_arns   = [aws_lb_target_group.web.arn]

  launch_template {
    id      = aws_launch_template.web.id
    version = "$Latest"
  }

  tag {
    key                 = "Name"
    value               = "web-asg"
    propagate_at_launch = true
  }
}

# Application Load Balancer
resource "aws_lb" "web" {
  name               = "web-alb"
  internal           = false
  load_balancer_type = "application"
  security_groups    = [aws_security_group.alb.id]
  subnets            = aws_subnet.public[*].id
}

resource "aws_lb_target_group" "web" {
  name     = "web-tg"
  port     = 80
  protocol = "HTTP"
  vpc_id   = aws_vpc.main.id

  health_check {
    path                = "/"
    healthy_threshold   = 2
    unhealthy_threshold = 10
  }
}

resource "aws_lb_listener" "web" {
  load_balancer_arn = aws_lb.web.arn
  port              = 80
  protocol          = "HTTP"

  default_action {
    type             = "forward"
    target_group_arn = aws_lb_target_group.web.arn
  }
}

# Auto Scaling Policy
resource "aws_autoscaling_policy" "scale_up" {
  name                   = "scale-up"
  scaling_adjustment     = 1
  adjustment_type        = "ChangeInCapacity"
  cooldown               = 300
  autoscaling_group_name = aws_autoscaling_group.web.name
}

resource "aws_cloudwatch_metric_alarm" "high_cpu" {
  alarm_name          = "high-cpu"
  comparison_operator = "GreaterThanOrEqualToThreshold"
  evaluation_periods  = 2
  metric_name         = "CPUUtilization"
  namespace           = "AWS/EC2"
  period              = 120
  statistic           = "Average"
  threshold           = 80
  alarm_actions       = [aws_autoscaling_policy.scale_up.arn]

  dimensions = {
    AutoScalingGroupName = aws_autoscaling_group.web.name
  }
}
```

### EKS Cluster

```hcl
# EKS Cluster
resource "aws_eks_cluster" "main" {
  name     = "${var.environment}-cluster"
  role_arn = aws_iam_role.eks_cluster.arn
  version  = "1.28"

  vpc_config {
    subnet_ids              = concat(aws_subnet.public[*].id, aws_subnet.private[*].id)
    endpoint_private_access = true
    endpoint_public_access  = true
  }

  depends_on = [
    aws_iam_role_policy_attachment.eks_cluster_policy
  ]
}

# EKS Node Group
resource "aws_eks_node_group" "main" {
  cluster_name    = aws_eks_cluster.main.name
  node_group_name = "${var.environment}-nodes"
  node_role_arn   = aws_iam_role.eks_node.arn
  subnet_ids      = aws_subnet.private[*].id

  scaling_config {
    desired_size = 2
    max_size     = 4
    min_size     = 1
  }

  instance_types = ["t3.medium"]

  depends_on = [
    aws_iam_role_policy_attachment.eks_node_policy,
    aws_iam_role_policy_attachment.eks_cni_policy,
    aws_iam_role_policy_attachment.eks_ecr_policy
  ]
}

# IAM Role for EKS Cluster
resource "aws_iam_role" "eks_cluster" {
  name = "${var.environment}-eks-cluster-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "eks.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_cluster_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSClusterPolicy"
  role       = aws_iam_role.eks_cluster.name
}

# IAM Role for EKS Nodes
resource "aws_iam_role" "eks_node" {
  name = "${var.environment}-eks-node-role"

  assume_role_policy = jsonencode({
    Version = "2012-10-17"
    Statement = [{
      Action = "sts:AssumeRole"
      Effect = "Allow"
      Principal = {
        Service = "ec2.amazonaws.com"
      }
    }]
  })
}

resource "aws_iam_role_policy_attachment" "eks_node_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKSWorkerNodePolicy"
  role       = aws_iam_role.eks_node.name
}

resource "aws_iam_role_policy_attachment" "eks_cni_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEKS_CNI_Policy"
  role       = aws_iam_role.eks_node.name
}

resource "aws_iam_role_policy_attachment" "eks_ecr_policy" {
  policy_arn = "arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly"
  role       = aws_iam_role.eks_node.name
}

output "cluster_endpoint" {
  value = aws_eks_cluster.main.endpoint
}

output "cluster_certificate" {
  value     = aws_eks_cluster.main.certificate_authority[0].data
  sensitive = true
}
```

---

## Troubleshooting

### Common Errors

```bash
# 1. Provider not found
# Error: Failed to query available provider packages
# Solution: Run terraform init

# 2. State lock
# Error: Error acquiring the state lock
# Solution: 
terraform force-unlock <LOCK_ID>

# 3. Resource already exists
# Error: Resource already exists
# Solution: Import existing resource
terraform import aws_instance.web i-1234567890

# 4. Cycle detected
# Error: Cycle: aws_security_group.a, aws_security_group.b
# Solution: Break the cycle or use depends_on

# 5. Invalid count argument
# Error: The "count" value depends on resource attributes
# Solution: Use data sources or remove dependency

# 6. Required variable not set
# Error: No value for required variable
# Solution: Set variable in tfvars or command line
terraform apply -var="db_password=secret"

# 7. Permission denied
# Error: AccessDeniedException
# Solution: Check IAM permissions

# 8. Invalid resource type
# Error: Invalid resource type "aws_instanc"
# Solution: Check spelling, run terraform init
```

### Debugging

```bash
# Enable detailed logging
export TF_LOG=DEBUG
export TF_LOG_PATH=terraform.log
terraform apply

# Log levels: TRACE, DEBUG, INFO, WARN, ERROR

# Show state
terraform show
terraform state list
terraform state show aws_instance.web

# Validate configuration
terraform validate

# Check formatting
terraform fmt -check

# Plan with detailed output
terraform plan -out=plan.tfplan
terraform show -json plan.tfplan
```

### Recovery

```bash
# Backup state
terraform state pull > backup.tfstate

# Restore state
terraform state push backup.tfstate

# Taint resource (force recreation)
terraform taint aws_instance.web
terraform apply

# Untaint resource
terraform untaint aws_instance.web

# Replace resource (Terraform 0.15+)
terraform apply -replace=aws_instance.web

# Refresh state from actual infrastructure
terraform refresh
# Or with plan
terraform apply -refresh-only
```

---

## Quick Reference Card

```
+----------------------------------------------------------+
|                 TERRAFORM CHEAT SHEET                     |
+----------------------------------------------------------+

BASIC WORKFLOW
  terraform init          Initialize directory
  terraform plan          Preview changes
  terraform apply         Apply changes
  terraform destroy       Destroy resources

FORMATTING & VALIDATION
  terraform fmt           Format code
  terraform validate      Validate syntax

STATE MANAGEMENT
  terraform state list    List resources
  terraform state show    Show resource details
  terraform state mv      Rename resource
  terraform state rm      Remove from state
  terraform import        Import existing resource

WORKSPACES
  terraform workspace list     List workspaces
  terraform workspace new      Create workspace
  terraform workspace select   Switch workspace

OTHER COMMANDS
  terraform output        Show outputs
  terraform graph         Generate dependency graph
  terraform providers     Show providers
  terraform refresh       Refresh state

VARIABLES
  -var="key=value"         Set variable
  -var-file="file.tfvars"  Variable file
  TF_VAR_name=value        Environment variable

TARGETS
  -target=resource         Target specific resource
  -target=module.name      Target module

+----------------------------------------------------------+
```

---

*Document Created: February 14, 2026*
*Terraform version referenced: 1.6+*
