# AWS Complete Services Guide for DevOps Engineers

## Table of Contents
1. [Introduction to AWS](#introduction-to-aws)
2. [AWS Free Tier](#aws-free-tier)
3. [Compute Services](#1-compute-services)
4. [Storage Services](#2-storage-services)
5. [Database Services](#3-database-services)
6. [Networking & Content Delivery](#4-networking--content-delivery)
7. [Security, Identity & Compliance](#5-security-identity--compliance)
8. [Management & Governance](#6-management--governance)
9. [Developer Tools (DevOps Core)](#7-developer-tools-devops-core)
10. [Containers](#8-containers)
11. [Serverless](#9-serverless)
12. [Application Integration](#10-application-integration)
13. [Analytics](#11-analytics)
14. [Machine Learning & AI](#12-machine-learning--ai)
15. [Migration & Transfer](#13-migration--transfer)
16. [Internet of Things (IoT)](#14-internet-of-things-iot)
17. [Media Services](#15-media-services)
18. [End User Computing](#16-end-user-computing)
19. [Business Applications](#17-business-applications)
20. [Cost Management](#18-cost-management)
21. [DevOps Learning Path](#devops-learning-path)
22. [AWS Certifications for DevOps](#aws-certifications-for-devops)

---

## Introduction to AWS

**Amazon Web Services (AWS)** is the world's most comprehensive cloud platform, offering **200+ fully featured services** from data centers globally. AWS powers millions of customers including startups, enterprises, and government agencies.

### Why AWS for DevOps?

| Feature | Benefit |
|---------|---------|
| **Automation First** | Native support for Infrastructure as Code (IaC) |
| **CI/CD Tools** | Built-in CodePipeline, CodeBuild, CodeDeploy |
| **Container Support** | ECS, EKS, Fargate for container orchestration |
| **Monitoring** | CloudWatch, X-Ray for observability |
| **Scalability** | Auto Scaling, Load Balancing |
| **Security** | IAM, KMS, WAF for enterprise security |

---

## AWS Free Tier

AWS offers three types of free offers:

| Type | Description | Duration |
|------|-------------|----------|
| **Always Free** | Services that are always free within limits | Forever |
| **12 Months Free** | Free for 12 months after signup | 12 months |
| **Trials** | Short-term trial for specific services | Varies |

### Popular Free Tier Services:

| Service | Free Tier Limits |
|---------|-----------------|
| EC2 | 750 hours/month t2.micro or t3.micro |
| S3 | 5 GB storage |
| RDS | 750 hours/month db.t2.micro |
| Lambda | 1 million requests/month |
| DynamoDB | 25 GB storage, 25 RCU, 25 WCU |
| CloudWatch | 10 custom metrics |
| SNS | 1 million publishes |
| SQS | 1 million requests |
| CodeBuild | 100 build minutes/month |
| CodePipeline | 1 active pipeline |

---

## 1. COMPUTE SERVICES

### Amazon EC2 (Elastic Compute Cloud)
**What it does:** Provides resizable virtual servers (instances) in the cloud.

**Detailed Explanation:**
- Launch virtual machines with various OS (Linux, Windows, macOS)
- Choose from 500+ instance types optimized for different workloads
- Scale up/down based on demand
- Pay only for what you use

**Instance Families:**

| Family | Purpose | Use Cases |
|--------|---------|-----------|
| **T** | Burstable | Dev/test, small websites |
| **M** | General Purpose | Web servers, app servers |
| **C** | Compute Optimized | Batch processing, gaming |
| **R** | Memory Optimized | In-memory databases, caching |
| **P, G** | GPU Instances | ML training, graphics |
| **I, D** | Storage Optimized | Data warehousing, file systems |

**Pricing (US East - N. Virginia):**

| Instance Type | vCPU | Memory | On-Demand/hr | Reserved/hr (1yr) | Spot Price |
|--------------|------|--------|--------------|-------------------|------------|
| t3.micro | 2 | 1 GB | $0.0104 | $0.0066 | ~$0.003 |
| t3.small | 2 | 2 GB | $0.0208 | $0.0132 | ~$0.006 |
| t3.medium | 2 | 4 GB | $0.0416 | $0.0264 | ~$0.012 |
| t3.large | 2 | 8 GB | $0.0832 | $0.0528 | ~$0.025 |
| m5.large | 2 | 8 GB | $0.096 | $0.061 | ~$0.035 |
| m5.xlarge | 4 | 16 GB | $0.192 | $0.122 | ~$0.070 |
| c5.large | 2 | 4 GB | $0.085 | $0.054 | ~$0.030 |
| r5.large | 2 | 16 GB | $0.126 | $0.080 | ~$0.045 |

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Deploy application servers
- Run CI/CD agents
- Host development environments

---

### Amazon EC2 Auto Scaling
**What it does:** Automatically adjusts EC2 capacity based on demand.

**Detailed Explanation:**
- Maintains application availability
- Adds/removes instances based on policies
- Integrates with CloudWatch metrics and alarms
- Supports predictive scaling using ML

**Key Components:**
- **Launch Template/Configuration:** Defines instance settings
- **Auto Scaling Group (ASG):** Collection of EC2 instances
- **Scaling Policies:** Rules for when to scale

**Pricing:** **FREE** (You only pay for EC2 instances launched)

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Ensure high availability
- Handle traffic spikes automatically
- Reduce costs during low-demand periods

---

### AWS Lambda
**What it does:** Run code without provisioning or managing servers.

**Detailed Explanation:**
- Upload code and Lambda runs it
- Supports Python, Node.js, Java, Go, Ruby, .NET, Custom Runtime
- Scales automatically from 0 to thousands of concurrent executions
- Pay only for compute time (billed per millisecond)
- Max execution time: 15 minutes

**Use Cases:**
- API backends with API Gateway
- Data processing (S3 triggers)
- Scheduled tasks (cron jobs)
- Stream processing (Kinesis, DynamoDB Streams)

**Pricing:**

| Component | Price |
|-----------|-------|
| Requests | $0.20 per 1 million requests |
| Duration | $0.0000166667 per GB-second |
| Free Tier | 1M requests + 400,000 GB-seconds/month |

**Cost Example:**
- 10M requests/month, 200ms avg, 512MB memory
- Cost ≈ $2.00 + $16.67 = ~$18.67/month

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Automate infrastructure tasks
- Run deployment scripts
- Process logs and alerts
- Serverless microservices

---

### Amazon Lightsail
**What it does:** Simple virtual private servers for beginners.

**Detailed Explanation:**
- Pre-configured with OS, development stacks (LAMP, Node.js, WordPress)
- Fixed monthly pricing (no surprises)
- Includes storage, data transfer, static IP
- Good for simple websites, dev environments

**Pricing:**

| Plan | vCPU | RAM | SSD | Transfer | Price/month |
|------|------|-----|-----|----------|-------------|
| Nano | 1 | 512 MB | 20 GB | 1 TB | $3.50 |
| Micro | 1 | 1 GB | 40 GB | 2 TB | $5.00 |
| Small | 1 | 2 GB | 60 GB | 3 TB | $10.00 |
| Medium | 2 | 4 GB | 80 GB | 4 TB | $20.00 |
| Large | 2 | 8 GB | 160 GB | 5 TB | $40.00 |

**DevOps Relevance:** ⭐⭐⭐ (Good for learning)
- Quick prototyping
- Small project hosting

---

### AWS Elastic Beanstalk
**What it does:** Platform as a Service (PaaS) for deploying web applications.

**Detailed Explanation:**
- Upload code and Beanstalk handles infrastructure
- Supports Java, .NET, PHP, Node.js, Python, Ruby, Go, Docker
- Auto-configures EC2, Load Balancer, Auto Scaling, RDS
- Version management and rollback capability

**Pricing:** **FREE** (You pay for underlying resources - EC2, RDS, etc.)

**DevOps Relevance:** ⭐⭐⭐⭐ (Very Important)
- Rapid application deployment
- Environment management
- Blue/Green deployments

---

### AWS Fargate
**What it does:** Serverless compute engine for containers.

**Detailed Explanation:**
- Run containers without managing servers
- Works with ECS and EKS
- Define CPU and memory requirements
- AWS handles provisioning, scaling, patching

**Pricing (per vCPU and GB memory per hour):**

| Resource | Linux Price | Windows Price |
|----------|-------------|---------------|
| vCPU | $0.04048/hour | $0.0999/hour |
| Memory (GB) | $0.004445/hour | $0.01095/hour |

**Cost Example:**
- 1 vCPU, 2GB memory, 730 hours (1 month)
- Cost = (0.04048 × 730) + (0.004445 × 2 × 730) = $29.55 + $6.49 = ~$36.04/month

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Container deployments without cluster management
- Microservices architecture

---

### AWS Batch
**What it does:** Run batch computing workloads at any scale.

**Detailed Explanation:**
- Manage and run batch computing jobs
- Automatically provisions optimal compute resources
- Uses EC2 or Fargate
- Great for data processing, simulations, analytics

**Pricing:** **FREE** (Pay for EC2/Fargate resources used)

**DevOps Relevance:** ⭐⭐⭐ (Good for data pipelines)

---

### AWS App Runner
**What it does:** Build and run containerized web applications quickly.

**Detailed Explanation:**
- Deploy from source code or container image
- Automatic builds, deployments, scaling
- Built-in load balancing and TLS
- Zero infrastructure management

**Pricing:**

| Resource | Price |
|----------|-------|
| vCPU | $0.064/vCPU-hour |
| Memory | $0.007/GB-hour |
| Provisioned instances | $0.007/GB-hour (for memory) |

**DevOps Relevance:** ⭐⭐⭐⭐ (Very Important)

---

### AWS Outposts
**What it does:** Run AWS infrastructure on-premises.

**Detailed Explanation:**
- AWS-managed infrastructure in your data center
- Same hardware as AWS regions
- Hybrid cloud architecture
- Low-latency access to on-premises systems

**Pricing:** Starts at ~$5,000/month (varies by configuration)

**DevOps Relevance:** ⭐⭐⭐ (Hybrid environments)

---

### AWS Wavelength
**What it does:** Ultra-low latency applications for 5G networks.

**DevOps Relevance:** ⭐⭐ (Niche - 5G applications)

---

### Amazon EC2 Image Builder
**What it does:** Automate creation of secure, compliant VM images.

**Detailed Explanation:**
- Create golden images (AMIs) automatically
- Include security patches and configurations
- Schedule builds periodically
- Test images before deployment

**Pricing:** **FREE** (Pay for EC2 instances during build)

**DevOps Relevance:** ⭐⭐⭐⭐ (Very Important)
- Bake configurations into images
- Immutable infrastructure

---

## 2. STORAGE SERVICES

### Amazon S3 (Simple Storage Service)
**What it does:** Object storage with unlimited scalability.

**Detailed Explanation:**
- Store any amount of data (files, images, videos, backups)
- 99.999999999% (11 9's) durability
- Multiple storage classes for cost optimization
- Versioning, lifecycle policies, replication
- Static website hosting

**Storage Classes:**

| Class | Use Case | Price/GB/month |
|-------|----------|----------------|
| S3 Standard | Frequently accessed | $0.023 |
| S3 Intelligent-Tiering | Unknown access patterns | $0.023 |
| S3 Standard-IA | Infrequent access | $0.0125 |
| S3 One Zone-IA | Infrequent, single AZ | $0.01 |
| S3 Glacier Instant | Archive, instant access | $0.004 |
| S3 Glacier Flexible | Archive, minutes access | $0.0036 |
| S3 Glacier Deep Archive | Long-term archive | $0.00099 |

**Additional Costs:**

| Operation | Price |
|-----------|-------|
| PUT, COPY, POST | $0.005 per 1,000 requests |
| GET, SELECT | $0.0004 per 1,000 requests |
| Data Transfer OUT | $0.09/GB (first 10 TB) |

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Store artifacts, logs, backups
- Host static websites
- Terraform state files
- Container registry

---

### Amazon EBS (Elastic Block Store)
**What it does:** Block storage volumes for EC2 instances.

**Detailed Explanation:**
- Persistent storage that survives instance termination
- Snapshots for backup
- Different volume types for different needs
- Encryption at rest and in transit

**Volume Types:**

| Type | IOPS | Throughput | Price/GB/month | Use Case |
|------|------|------------|----------------|----------|
| gp3 (General SSD) | 3,000-16,000 | 125-1,000 MB/s | $0.08 | Most workloads |
| gp2 (General SSD) | 100-16,000 | 128-250 MB/s | $0.10 | Legacy |
| io2 (Provisioned SSD) | Up to 256,000 | 4,000 MB/s | $0.125 | Databases |
| st1 (Throughput HDD) | 500 | 500 MB/s | $0.045 | Big data |
| sc1 (Cold HDD) | 250 | 250 MB/s | $0.015 | Infrequent access |

**Snapshot Pricing:** $0.05/GB/month

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Boot volumes for EC2
- Database storage
- Application data

---

### Amazon EFS (Elastic File System)
**What it does:** Managed file storage for Linux workloads.

**Detailed Explanation:**
- Shared file system across multiple EC2 instances
- POSIX-compliant (NFS protocol)
- Automatic scaling (petabytes)
- Multi-AZ for high availability

**Pricing:**

| Storage Class | Price/GB/month |
|---------------|----------------|
| EFS Standard | $0.30 |
| EFS Standard-IA | $0.016 |
| EFS One Zone | $0.16 |
| EFS One Zone-IA | $0.0133 |

**DevOps Relevance:** ⭐⭐⭐⭐ (Very Important)
- Shared configuration files
- Container persistent storage

---

### Amazon FSx
**What it does:** Managed file systems for Windows, Lustre, NetApp, OpenZFS.

**FSx for Windows File Server:**
- Windows-native file system
- Active Directory integration
- SMB protocol

**Pricing:** Starting at $0.013/GB/month (HDD) to $0.23/GB/month (SSD)

---

### AWS Backup
**What it does:** Centralized backup across AWS services.

**Pricing:**
- Backup storage: $0.05/GB/month
- Cross-region copies: $0.05/GB transferred

**DevOps Relevance:** ⭐⭐⭐⭐ (Very Important)
- Disaster recovery
- Compliance requirements

---

### AWS Storage Gateway
**What it does:** Hybrid storage connecting on-premises to cloud.

**Pricing:** Varies by gateway type ($0.01-$0.023/GB/month)

---

## 3. DATABASE SERVICES

### Amazon RDS (Relational Database Service)
**What it does:** Managed relational databases.

**Supported Engines:**
- MySQL, PostgreSQL, MariaDB
- Oracle, SQL Server
- Amazon Aurora (MySQL/PostgreSQL compatible)

**Pricing (db.t3.micro, US East):**

| Engine | On-Demand/hour | Multi-AZ/hour |
|--------|----------------|---------------|
| MySQL | $0.017 | $0.034 |
| PostgreSQL | $0.018 | $0.036 |
| MariaDB | $0.017 | $0.034 |

**Storage Pricing:**
- General Purpose SSD: $0.115/GB/month
- Provisioned IOPS: $0.125/GB/month + $0.10/IOPS

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Application databases
- Automated backups and patching

---

### Amazon Aurora
**What it does:** MySQL/PostgreSQL compatible with 5x performance.

**Pricing:**
- Aurora Standard: $0.10/ACU-hour
- Aurora Serverless v2: $0.12/ACU-hour
- Storage: $0.10/GB/month
- I/O: $0.20 per million requests

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- High-performance databases
- Auto-scaling capability

---

### Amazon DynamoDB
**What it does:** Serverless NoSQL key-value database.

**Detailed Explanation:**
- Single-digit millisecond performance
- Automatic scaling
- Built-in security and backup
- Global tables for multi-region

**Pricing:**

| Mode | Read | Write |
|------|------|-------|
| On-Demand | $1.25/million reads | $1.25/million writes |
| Provisioned | $0.00013/RCU/hour | $0.00065/WCU/hour |

**Storage:** $0.25/GB/month

**Free Tier:** 25 GB storage, 25 RCUs, 25 WCUs

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Session storage
- Configuration data
- Terraform locks

---

### Amazon ElastiCache
**What it does:** In-memory caching (Redis, Memcached).

**Pricing (cache.t3.micro):**
- Redis: $0.017/hour
- Memcached: $0.016/hour

**DevOps Relevance:** ⭐⭐⭐⭐ (Very Important)
- Session caching
- Database query caching

---

### Amazon Redshift
**What it does:** Cloud data warehouse.

**Pricing:**
- dc2.large (On-Demand): $0.25/hour
- Serverless: $0.36/RPU-hour

**DevOps Relevance:** ⭐⭐⭐ (Analytics/BI)

---

### Amazon DocumentDB
**What it does:** MongoDB-compatible document database.

**Pricing:** Starting at $0.042/hour (db.t3.medium)

---

### Amazon Neptune
**What it does:** Graph database service.

**Pricing:** Starting at $0.104/hour (db.t3.medium)

---

### Amazon Keyspaces
**What it does:** Apache Cassandra-compatible service.

**Pricing:**
- On-demand reads: $0.25/million
- On-demand writes: $1.25/million

---

### Amazon Timestream
**What it does:** Time series database for IoT and operational data.

**Pricing:**
- Writes: $0.50/million
- Memory storage: $0.036/GB-hour
- Magnetic storage: $0.03/GB/month

---

### AWS Database Migration Service (DMS)
**What it does:** Migrate databases to AWS.

**Pricing:**
- On-demand: $0.018/hour (dms.t2.micro)
- Storage: $0.115/GB/month

**DevOps Relevance:** ⭐⭐⭐⭐ (Migrations)

---

## 4. NETWORKING & CONTENT DELIVERY

### Amazon VPC (Virtual Private Cloud)
**What it does:** Isolated virtual network for AWS resources.

**Key Components:**
- **Subnets:** Segments within VPC (public/private)
- **Route Tables:** Control traffic routing
- **Internet Gateway:** Connect to internet
- **NAT Gateway:** Private subnet internet access
- **Security Groups:** Instance-level firewall
- **NACLs:** Subnet-level firewall
- **VPC Peering:** Connect VPCs

**Pricing:**
- VPC: **FREE**
- NAT Gateway: $0.045/hour + $0.045/GB processed
- VPC Endpoints (Gateway): FREE
- VPC Endpoints (Interface): $0.01/hour/AZ

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Network architecture
- Security isolation

---

### Amazon CloudFront
**What it does:** Content Delivery Network (CDN).

**Detailed Explanation:**
- Cache content at edge locations globally
- Reduce latency for users worldwide
- DDoS protection included
- HTTPS support

**Pricing:**

| Region | First 10 TB/month |
|--------|-------------------|
| North America | $0.085/GB |
| Europe | $0.085/GB |
| Asia Pacific | $0.120/GB |
| South America | $0.250/GB |

**HTTPS Requests:** $0.0100 per 10,000 requests

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Speed up application delivery
- Reduce origin load

---

### Amazon Route 53
**What it does:** Scalable DNS and domain registration.

**Pricing:**
- Hosted Zone: $0.50/month
- Standard Queries: $0.40/million
- Domain Registration: $9-35/year (varies by TLD)

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- DNS management
- Health checks and failover

---

### Elastic Load Balancing (ELB)
**What it does:** Distribute incoming traffic across targets.

**Types:**

| Type | Use Case | Price/hour |
|------|----------|------------|
| Application LB (ALB) | HTTP/HTTPS, path-based routing | $0.0225 |
| Network LB (NLB) | Ultra-high performance, TCP/UDP | $0.0225 |
| Gateway LB (GWLB) | Third-party appliances | $0.0125 |
| Classic LB | Legacy | $0.025 |

**LCU (Load Balancer Capacity Units):** $0.008/LCU-hour

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- High availability
- Blue/green deployments

---

### AWS Direct Connect
**What it does:** Dedicated network connection to AWS.

**Pricing:**
- Port hours: $0.03-0.22/hour (varies by capacity)
- Data transfer: $0.02/GB

---

### AWS VPN
**What it does:** Secure connection between on-premises and AWS.

**Pricing:**
- VPN connection: $0.05/hour
- Data transfer: $0.09/GB

---

### AWS Transit Gateway
**What it does:** Connect VPCs and on-premises networks at scale.

**Pricing:**
- Attachment: $0.05/hour
- Data processing: $0.02/GB

**DevOps Relevance:** ⭐⭐⭐⭐ (Multi-VPC environments)

---

### Amazon API Gateway
**What it does:** Create, publish, and manage APIs.

**Pricing:**

| Type | Price |
|------|-------|
| REST API | $3.50 per million requests |
| HTTP API | $1.00 per million requests |
| WebSocket | $1.00 per million messages |

**Free Tier:** 1 million API calls/month

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Expose Lambda functions as APIs
- API versioning and throttling

---

### AWS Global Accelerator
**What it does:** Improve global application availability and performance.

**Pricing:**
- Fixed fee: $0.025/hour
- Data transfer: $0.015-0.09/GB

---

### AWS PrivateLink
**What it does:** Private connectivity to AWS services without internet.

**Pricing:**
- VPC endpoint: $0.01/hour/AZ
- Data processed: $0.01/GB

---

## 5. SECURITY, IDENTITY & COMPLIANCE

### AWS IAM (Identity and Access Management)
**What it does:** Manage access to AWS services and resources.

**Key Concepts:**
- **Users:** Individual identities
- **Groups:** Collection of users
- **Roles:** Assumed by services/users
- **Policies:** JSON documents defining permissions

**Pricing:** **FREE**

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Principle of least privilege
- Service roles for automation

---

### AWS IAM Identity Center (SSO)
**What it does:** Single sign-on for AWS accounts and applications.

**Pricing:** **FREE**

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Centralized access management

---

### Amazon Cognito
**What it does:** User authentication and authorization.

**Pricing:**

| Feature | Price |
|---------|-------|
| MAUs (first 50,000) | FREE |
| MAUs (next 50,000) | $0.0055/MAU |
| MAUs (above 100,000) | $0.0046/MAU |

---

### Amazon GuardDuty
**What it does:** Intelligent threat detection.

**Pricing:**
- VPC Flow Logs: $1.00/GB (first 500 GB)
- CloudTrail Events: $4.00/million events
- DNS Logs: $1.00/GB

**DevOps Relevance:** ⭐⭐⭐⭐ (Security monitoring)

---

### Amazon Inspector
**What it does:** Automated security assessment.

**Pricing:**
- EC2 scanning: $1.258/instance/month
- Container scanning: $0.09 per image scan

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Vulnerability scanning in CI/CD

---

### AWS WAF (Web Application Firewall)
**What it does:** Protect web applications from common attacks.

**Pricing:**
- Web ACL: $5.00/month
- Rules: $1.00/rule/month
- Requests: $0.60/million

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- SQL injection protection
- XSS protection

---

### AWS Shield
**What it does:** DDoS protection.

**Pricing:**
- Shield Standard: **FREE** (included with CloudFront, ELB)
- Shield Advanced: $3,000/month + data transfer

---

### AWS KMS (Key Management Service)
**What it does:** Create and manage encryption keys.

**Pricing:**
- Customer managed keys: $1.00/month
- API requests: $0.03/10,000 requests

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Encrypt data at rest
- Secrets encryption

---

### AWS Secrets Manager
**What it does:** Rotate, manage, and retrieve secrets.

**Pricing:**
- Secret: $0.40/secret/month
- API calls: $0.05/10,000 requests

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Store database credentials
- API keys management

---

### AWS Certificate Manager (ACM)
**What it does:** Provision and manage SSL/TLS certificates.

**Pricing:** **FREE** (for AWS services like CloudFront, ALB)

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- HTTPS everywhere

---

### AWS Security Hub
**What it does:** Unified security view and compliance checks.

**Pricing:**
- First 10,000 findings/month: $0.0010/finding

---

### Amazon Macie
**What it does:** Discover and protect sensitive data in S3.

**Pricing:**
- First 1 GB/month: $1.00
- Additional GB: $1.00/GB

---

### AWS CloudHSM
**What it does:** Hardware security modules for cryptographic keys.

**Pricing:** $1.45/hour per HSM

---

## 6. MANAGEMENT & GOVERNANCE

### Amazon CloudWatch
**What it does:** Monitoring and observability platform.

**Features:**
- Metrics collection and dashboards
- Log aggregation and analysis
- Alarms and notifications
- Application insights

**Pricing:**

| Feature | Price |
|---------|-------|
| Custom Metrics | $0.30/metric/month |
| Dashboards | $3.00/dashboard/month |
| Logs Ingestion | $0.50/GB |
| Logs Storage | $0.03/GB/month |
| Alarms | $0.10/alarm/month |

**Free Tier:** 10 metrics, 5 GB log data, 10 alarms

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Application monitoring
- Infrastructure metrics
- Log analysis

---

### AWS CloudFormation
**What it does:** Infrastructure as Code (IaC).

**Detailed Explanation:**
- Define infrastructure in YAML/JSON templates
- Version control infrastructure
- Automatic rollback on failures
- Drift detection

**Pricing:** **FREE** (Pay for resources created)

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Infrastructure automation
- Repeatable deployments

---

### AWS CloudTrail
**What it does:** Track user activity and API usage.

**Pricing:**
- Management events (first trail): FREE
- Additional trails: $2.00/100,000 events
- Data events: $0.10/100,000 events

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Audit logging
- Security investigations

---

### AWS Config
**What it does:** Track resource configurations and compliance.

**Pricing:**
- Configuration items: $0.003/item
- Rule evaluations: $0.001/evaluation

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Compliance monitoring
- Configuration history

---

### AWS Systems Manager
**What it does:** Operational hub for AWS resources.

**Features:**
- Session Manager (SSH without port 22)
- Parameter Store (config/secrets)
- Patch Manager
- Run Command
- Automation

**Pricing:**
- Most features: **FREE**
- Advanced Parameter Store: $0.05/parameter/month
- On-demand capacity: $0.00695/step

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Server management
- Patch automation

---

### AWS Trusted Advisor
**What it does:** Best practice recommendations.

**Categories:**
- Cost Optimization
- Performance
- Security
- Fault Tolerance
- Service Limits

**Pricing:**
- Basic (7 checks): **FREE**
- Full (50+ checks): Business/Enterprise Support required

---

### AWS Organizations
**What it does:** Centrally manage multiple AWS accounts.

**Pricing:** **FREE**

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Multi-account strategy
- Service Control Policies

---

### AWS Control Tower
**What it does:** Set up and govern multi-account AWS environment.

**Pricing:** **FREE** (Pay for resources created)

---

### AWS Service Catalog
**What it does:** Create and manage approved IT service catalogs.

**Pricing:** **FREE**

---

### AWS Well-Architected Tool
**What it does:** Review and improve workloads.

**Pricing:** **FREE**

**DevOps Relevance:** ⭐⭐⭐⭐ (Architecture reviews)

---

## 7. DEVELOPER TOOLS (DevOps Core)

### AWS CodeCommit
**What it does:** Fully managed Git repositories.

**Features:**
- Private Git hosting
- Encryption at rest and in transit
- IAM integration
- Triggers for Lambda/SNS

**Pricing:**

| Feature | Free Tier | Additional |
|---------|-----------|------------|
| Users | 5 active/month | $1.00/user/month |
| Storage | 50 GB/month | $0.06/GB/month |
| Git requests | 10,000/month | $0.001/request |

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Source code management
- Integration with CI/CD

---

### AWS CodeBuild
**What it does:** Fully managed build service.

**Features:**
- Compiles code, runs tests, produces packages
- Scales automatically
- Pre-configured environments or custom Docker images
- Pay per build minute

**Pricing:**

| Compute Type | Price/minute |
|--------------|--------------|
| build.general1.small | $0.005 |
| build.general1.medium | $0.010 |
| build.general1.large | $0.020 |
| build.general1.2xlarge | $0.040 |

**Free Tier:** 100 build minutes/month (general1.small or arm1.small)

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- CI pipelines
- Build and test automation

---

### AWS CodeDeploy
**What it does:** Automate code deployments.

**Features:**
- Deploy to EC2, Lambda, ECS, on-premises
- Blue/Green deployments
- Rolling deployments
- Automatic rollback

**Pricing:**
- EC2/On-premises: **FREE**
- ECS/Lambda: $0.02 per deployment

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Zero-downtime deployments
- Deployment automation

---

### AWS CodePipeline
**What it does:** Continuous delivery service.

**Features:**
- Orchestrate CI/CD workflows
- Integrate with GitHub, CodeCommit, Jenkins
- Visual pipeline editor
- Automatic triggers on commits

**Pricing:**
- $1.00/active pipeline/month
- **Free Tier:** 1 pipeline FREE forever

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- End-to-end CI/CD
- Multi-stage deployments

---

### AWS CodeArtifact
**What it does:** Artifact repository management.

**Features:**
- Host npm, PyPI, Maven, NuGet packages
- Cache public packages
- IAM integration

**Pricing:**
- Storage: $0.05/GB/month
- Requests: $0.05/10,000 requests

**DevOps Relevance:** ⭐⭐⭐⭐ (Very Important)
- Package management
- Dependency caching

---

### AWS X-Ray
**What it does:** Analyze and debug distributed applications.

**Features:**
- End-to-end tracing
- Service map visualization
- Performance bottleneck detection
- Error analysis

**Pricing:**
- Traces recorded: $5.00/million
- Traces retrieved: $0.50/million
- **Free Tier:** 100,000 traces recorded, 1M traces retrieved

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Microservices debugging
- Performance optimization

---

### AWS Cloud9
**What it does:** Cloud-based IDE.

**Features:**
- Browser-based development
- Terminal access
- Collaborative editing
- Pre-configured for AWS

**Pricing:** **FREE** (Pay for EC2 instance)

**DevOps Relevance:** ⭐⭐⭐ (Development)

---

### AWS CloudShell
**What it does:** Browser-based shell with AWS CLI.

**Pricing:** **FREE**

**DevOps Relevance:** ⭐⭐⭐⭐ (Quick access to CLI)

---

### AWS Fault Injection Simulator
**What it does:** Chaos engineering service.

**Features:**
- Simulate failures
- Test resilience
- Controlled experiments

**Pricing:**
- $0.10/action minute

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Chaos engineering
- Resilience testing

---

### AWS Proton
**What it does:** Automated infrastructure provisioning.

**Pricing:** **FREE** (Pay for resources)

---

## 8. CONTAINERS

### Amazon ECS (Elastic Container Service)
**What it does:** Container orchestration service.

**Features:**
- Docker container management
- Integration with other AWS services
- Support for EC2 or Fargate launch types
- Task definitions for container configuration

**Pricing:**
- ECS (Control Plane): **FREE**
- Pay for EC2/Fargate resources

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Container deployments
- Microservices architecture

---

### Amazon EKS (Elastic Kubernetes Service)
**What it does:** Managed Kubernetes service.

**Features:**
- Upstream Kubernetes compatibility
- Automatic version upgrades
- Integration with AWS services
- Support for EC2 or Fargate

**Pricing:**
- EKS Cluster: $0.10/hour (~$73/month)
- Plus EC2/Fargate costs

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Kubernetes workloads
- Portable container orchestration

---

### Amazon ECR (Elastic Container Registry)
**What it does:** Docker container registry.

**Features:**
- Store, manage, deploy Docker images
- Image scanning for vulnerabilities
- Encryption at rest
- Cross-region and cross-account replication

**Pricing:**
- Storage: $0.10/GB/month
- Data transfer: Standard rates
- **Free Tier:** 500 MB/month

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Store container images
- CI/CD integration

---

### AWS Copilot
**What it does:** CLI for containerized applications.

**Features:**
- Simplified ECS/Fargate deployments
- Environment management
- Built-in monitoring

**Pricing:** **FREE**

**DevOps Relevance:** ⭐⭐⭐⭐ (Very Important)

---

### AWS App Mesh
**What it does:** Service mesh for microservices.

**Features:**
- Traffic management
- Service discovery
- Observability
- Security (mTLS)

**Pricing:** **FREE** (Pay for Envoy proxies)

**DevOps Relevance:** ⭐⭐⭐⭐ (Microservices)

---

## 9. SERVERLESS

### Serverless Architecture Overview

| Component | Service |
|-----------|---------|
| Compute | Lambda, Fargate |
| API | API Gateway |
| Data | DynamoDB, Aurora Serverless |
| Messaging | SQS, SNS, EventBridge |
| Orchestration | Step Functions |
| Storage | S3 |
| Auth | Cognito |

### AWS Step Functions
**What it does:** Coordinate distributed applications and microservices.

**Features:**
- Visual workflow designer
- Error handling and retries
- Parallel execution
- Integration with 200+ AWS services

**Pricing:**

| Workflow Type | Price |
|---------------|-------|
| Standard | $0.025/1,000 state transitions |
| Express | $1.00/million requests + duration |

**Free Tier:** 4,000 state transitions/month

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Workflow automation
- Pipeline orchestration

---

### Amazon EventBridge
**What it does:** Serverless event bus.

**Features:**
- Route events between AWS services
- SaaS integrations
- Event replay
- Schema registry

**Pricing:**
- Custom events: $1.00/million events
- AWS events: **FREE**
- Archive: $0.10/GB

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Event-driven architecture
- Automation triggers

---

## 10. APPLICATION INTEGRATION

### Amazon SQS (Simple Queue Service)
**What it does:** Fully managed message queuing.

**Features:**
- Decouple application components
- Standard and FIFO queues
- Dead letter queues
- Long polling

**Pricing:**

| Queue Type | Price/million requests |
|------------|----------------------|
| Standard | $0.40 |
| FIFO | $0.50 |

**Free Tier:** 1 million requests/month

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Async processing
- Load leveling

---

### Amazon SNS (Simple Notification Service)
**What it does:** Pub/sub messaging service.

**Features:**
- Push notifications
- SMS, email, HTTP endpoints
- Fan-out to multiple subscribers
- Mobile push notifications

**Pricing:**

| Delivery Type | Price |
|---------------|-------|
| Publishes | $0.50/million |
| HTTP/S deliveries | $0.60/million |
| Email | $2.00/100,000 |
| SMS | $0.00645-0.20 per message |

**Free Tier:** 1 million publishes, 100,000 HTTP deliveries

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Alerts and notifications
- System events

---

### Amazon MQ
**What it does:** Managed message broker (ActiveMQ, RabbitMQ).

**Pricing:**
- mq.t3.micro: $0.027/hour
- mq.m5.large: $0.227/hour

---

### AWS AppSync
**What it does:** Managed GraphQL API service.

**Pricing:**
- Queries/Mutations: $4.00/million
- Real-time updates: $2.00/million

---

## 11. ANALYTICS

### Amazon Athena
**What it does:** Interactive query service for S3 data.

**Features:**
- Standard SQL queries
- Serverless (no infrastructure)
- Query data in place
- Supports many formats (CSV, JSON, Parquet, ORC)

**Pricing:** $5.00/TB scanned

**Tips:**
- Use columnar formats (Parquet) to reduce costs
- Partition data

**DevOps Relevance:** ⭐⭐⭐⭐ (Log analysis)

---

### Amazon Kinesis
**What it does:** Real-time streaming data.

**Services:**

| Service | Use Case | Pricing |
|---------|----------|---------|
| Data Streams | Collect streaming data | $0.015/shard-hour + $0.014/million PUT |
| Data Firehose | Load streaming data | $0.029/GB |
| Data Analytics | Analyze streaming data | $0.11/KPU-hour |
| Video Streams | Process video streams | $0.0085/GB ingested |

**DevOps Relevance:** ⭐⭐⭐⭐ (Log streaming)

---

### Amazon OpenSearch Service
**What it does:** Search and analytics engine.

**Pricing:**
- t3.small.search: $0.036/hour
- m5.large.search: $0.096/hour

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Log analysis, ELK alternative)

---

### AWS Glue
**What it does:** Serverless data integration (ETL).

**Pricing:**
- $0.44/DPU-hour (standard)
- $0.075/DPU-hour (flex)

---

### Amazon QuickSight
**What it does:** Business intelligence and visualization.

**Pricing:**
- Author: $18-24/user/month
- Reader: $0.30/session (max $5/month)

---

### Amazon EMR
**What it does:** Big data processing (Spark, Hadoop).

**Pricing:** EC2 cost + EMR fee (varies by instance type)

---

## 12. MACHINE LEARNING & AI

### Amazon SageMaker
**What it does:** Build, train, and deploy ML models.

**Pricing:**
- Notebook instances: $0.05-0.269/hour
- Training: $0.126/hour (ml.m5.large)
- Hosting: $0.077/hour (ml.t2.medium)

**DevOps Relevance:** ⭐⭐⭐⭐ (MLOps)

---

### Amazon Bedrock
**What it does:** Foundation models for generative AI.

**Pricing:** Varies by model (per input/output tokens)

---

### Amazon CodeGuru
**What it does:** ML-powered code reviews.

**Pricing:**
- Reviewer: $0.75/100 lines
- Profiler: $0.005/sampling hour

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Code quality)

---

### Amazon DevOps Guru
**What it does:** ML-powered operational insights.

**Pricing:**
- $0.0028/resource-hour

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Anomaly detection)

---

## 13. MIGRATION & TRANSFER

### AWS Migration Hub
**What it does:** Track application migrations.

**Pricing:** **FREE**

---

### AWS Application Migration Service
**What it does:** Lift and shift migrations (formerly CloudEndure).

**Pricing:** **FREE** for 90 days, then $0.00556/hour/server

---

### AWS DataSync
**What it does:** Automated data transfer.

**Pricing:** $0.0125/GB transferred

---

### AWS Transfer Family
**What it does:** SFTP, FTPS, FTP to S3/EFS.

**Pricing:** $0.30/hour + $0.04/GB transferred

---

### AWS Snow Family

| Device | Capacity | Use Case | Pricing |
|--------|----------|----------|---------|
| Snowcone | 8 TB | Small edge | $60/day |
| Snowball Edge | 80-210 TB | Petabyte migration | $300/day |
| Snowmobile | 100 PB | Exabyte migration | Contact AWS |

---

## 14. INTERNET OF THINGS (IoT)

### AWS IoT Core
**What it does:** Connect devices to the cloud.

**Pricing:**
- Connectivity: $0.08/million minutes
- Messaging: $1.00/million messages
- Rules Engine: $0.15/million rules triggered

---

### AWS IoT Greengrass
**What it does:** Local compute for IoT devices.

**Pricing:**
- $0.16/device/month

---

## 15. MEDIA SERVICES

### Amazon Elastic Transcoder
**What it does:** Media transcoding.

**Pricing:** $0.015-0.030/minute

---

### AWS Elemental MediaConvert
**What it does:** File-based video transcoding.

**Pricing:** $0.0075-0.024/minute

---

### Amazon Interactive Video Service (IVS)
**What it does:** Live streaming.

**Pricing:**
- Basic input: $0.0020/minute
- Standard output: $0.0050/hour viewed

---

## 16. END USER COMPUTING

### Amazon WorkSpaces
**What it does:** Virtual desktops.

**Pricing:**

| Bundle | Monthly |
|--------|---------|
| Standard (2 vCPU, 4GB) | $25 |
| Performance (2 vCPU, 8GB) | $41 |
| Power (4 vCPU, 16GB) | $66 |

---

### Amazon AppStream 2.0
**What it does:** Application streaming.

**Pricing:** $0.032-1.092/hour (varies by instance)

---

## 17. BUSINESS APPLICATIONS

### Amazon Connect
**What it does:** Cloud contact center.

**Pricing:**
- Voice: $0.018/minute
- Chat: $0.004/message

---

### Amazon SES (Simple Email Service)
**What it does:** Email sending service.

**Pricing:**
- $0.10/1,000 emails
- **Free from EC2:** 62,000 emails/month

**DevOps Relevance:** ⭐⭐⭐⭐ (Notifications)

---

### Amazon Pinpoint
**What it does:** Multi-channel marketing.

**Pricing:**
- $0.0012-0.006/email
- $0.0065/SMS (US)

---

## 18. COST MANAGEMENT

### AWS Cost Explorer
**What it does:** Visualize and analyze costs.

**Pricing:**
- Default: **FREE**
- Hourly granularity: $0.01/request

---

### AWS Budgets
**What it does:** Set custom cost and usage budgets.

**Pricing:**
- First 2 budgets: **FREE**
- Additional: $0.02/budget/day

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Cost monitoring
- Alert on overspend

---

### AWS Compute Optimizer
**What it does:** Right-sizing recommendations.

**Pricing:** **FREE**

**DevOps Relevance:** ⭐⭐⭐⭐⭐ (Essential)
- Cost optimization

---

### Savings Plans
**What it does:** Flexible pricing for compute.

**Types:**
- Compute Savings Plans: Up to 66% savings
- EC2 Instance Savings Plans: Up to 72% savings

---

## DevOps Learning Path

### Phase 1: Foundation (1-2 months)

| Topic | Services | Priority |
|-------|----------|----------|
| Cloud Basics | AWS Concepts, Regions, AZs | ⭐⭐⭐⭐⭐ |
| Compute | EC2, Auto Scaling | ⭐⭐⭐⭐⭐ |
| Networking | VPC, Route 53, ELB | ⭐⭐⭐⭐⭐ |
| Storage | S3, EBS, EFS | ⭐⭐⭐⭐⭐ |
| Security | IAM, KMS, Secrets Manager | ⭐⭐⭐⭐⭐ |

### Phase 2: DevOps Core (2-3 months)

| Topic | Services | Priority |
|-------|----------|----------|
| CI/CD | CodePipeline, CodeBuild, CodeDeploy | ⭐⭐⭐⭐⭐ |
| Infrastructure as Code | CloudFormation, Terraform | ⭐⭐⭐⭐⭐ |
| Containers | Docker, ECS, ECR, Fargate | ⭐⭐⭐⭐⭐ |
| Monitoring | CloudWatch, X-Ray | ⭐⭐⭐⭐⭐ |
| Source Control | CodeCommit, Git | ⭐⭐⭐⭐⭐ |

### Phase 3: Advanced DevOps (2-3 months)

| Topic | Services | Priority |
|-------|----------|----------|
| Kubernetes | EKS | ⭐⭐⭐⭐⭐ |
| Serverless | Lambda, API Gateway, Step Functions | ⭐⭐⭐⭐⭐ |
| Configuration | Systems Manager | ⭐⭐⭐⭐⭐ |
| Security | WAF, Shield, Inspector | ⭐⭐⭐⭐ |
| Compliance | Config, CloudTrail | ⭐⭐⭐⭐ |

### Phase 4: Specialization (Ongoing)

| Topic | Services | Priority |
|-------|----------|----------|
| Chaos Engineering | Fault Injection Simulator | ⭐⭐⭐⭐ |
| Cost Optimization | Cost Explorer, Budgets | ⭐⭐⭐⭐⭐ |
| MLOps | SageMaker | ⭐⭐⭐⭐ |
| Multi-Account | Organizations, Control Tower | ⭐⭐⭐⭐ |
| Service Mesh | App Mesh | ⭐⭐⭐ |

---

## AWS Certifications for DevOps

### Recommended Path:

```
┌─────────────────────────────┐
│  Cloud Practitioner (CLF)   │  ← Start here (Optional)
│       (Foundational)        │     2-4 weeks prep
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│ Solutions Architect         │  ← Foundation
│   Associate (SAA)           │     4-6 weeks prep
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│ Developer Associate (DVA)   │  ← Developer skills
│   OR SysOps Admin (SOA)     │     4-6 weeks prep
└─────────────┬───────────────┘
              │
              ▼
┌─────────────────────────────┐
│   DevOps Engineer           │  ← Your Goal!
│   Professional (DOP)        │     6-10 weeks prep
└─────────────────────────────┘
```

### Certification Details:

| Certification | Code | Exam Length | Questions | Passing Score | Cost |
|---------------|------|-------------|-----------|---------------|------|
| Cloud Practitioner | CLF-C02 | 90 min | 65 | 70% | $100 |
| Solutions Architect Associate | SAA-C03 | 130 min | 65 | 72% | $150 |
| Developer Associate | DVA-C02 | 130 min | 65 | 72% | $150 |
| SysOps Administrator | SOA-C02 | 180 min | 65 + labs | 72% | $150 |
| DevOps Engineer Professional | DOP-C02 | 180 min | 75 | 75% | $300 |

---

## Cost Estimation Examples

### Small Startup (Monthly)

| Resource | Specification | Cost |
|----------|--------------|------|
| EC2 | 2x t3.medium | $60 |
| ALB | 1 load balancer | $20 |
| RDS | 1x db.t3.micro | $15 |
| S3 | 50 GB | $1.15 |
| CloudWatch | Basic | $10 |
| NAT Gateway | 1 | $35 |
| **Total** | | **~$140/month** |

### Medium Company (Monthly)

| Resource | Specification | Cost |
|----------|--------------|------|
| EC2 | 10x m5.large | $700 |
| ALB | 2 | $45 |
| RDS | 2x db.m5.large Multi-AZ | $400 |
| ElastiCache | 2x cache.m5.large | $200 |
| S3 | 500 GB | $12 |
| CloudFront | 1 TB | $85 |
| CloudWatch | Enhanced | $100 |
| **Total** | | **~$1,550/month** |

### Large Enterprise (Monthly)

| Resource | Specification | Cost |
|----------|--------------|------|
| EKS | 3 clusters | $220 |
| EC2 | 50x mixed instances | $5,000 |
| RDS | Aurora clusters | $2,000 |
| ElastiCache | Redis cluster | $800 |
| S3 | 10 TB | $230 |
| CloudFront | 10 TB | $850 |
| Direct Connect | 1 Gbps | $1,100 |
| WAF | With Shield | $500 |
| Monitoring | Full stack | $500 |
| **Total** | | **~$11,200/month** |

---

## Cost Optimization Tips

### 1. Right-Sizing
- Use Compute Optimizer recommendations
- Monitor utilization with CloudWatch
- Start small, scale up as needed

### 2. Reserved Instances / Savings Plans
- 1-year commitment: 30-40% savings
- 3-year commitment: up to 72% savings

### 3. Spot Instances
- Up to 90% savings
- Good for: batch processing, CI/CD, dev environments

### 4. Auto Scaling
- Scale down during off-peak hours
- Use Target Tracking policies

### 5. Storage Optimization
- Use S3 Lifecycle policies
- Move infrequent data to Glacier
- Delete unused EBS volumes and snapshots

### 6. Network Optimization
- Use VPC endpoints to avoid NAT costs
- Cache content with CloudFront
- Use S3 Transfer Acceleration for global uploads

---

## Essential CLI Commands for DevOps

```bash
# Authentication
aws configure                          # Configure credentials
aws sts get-caller-identity            # Verify identity

# EC2
aws ec2 describe-instances             # List instances
aws ec2 start-instances --instance-ids i-xxx
aws ec2 stop-instances --instance-ids i-xxx

# S3
aws s3 ls                              # List buckets
aws s3 cp file.txt s3://bucket/        # Upload file
aws s3 sync . s3://bucket/             # Sync folder

# ECS
aws ecs list-clusters                  # List ECS clusters
aws ecs update-service --cluster xxx --service yyy --force-new-deployment

# Lambda
aws lambda list-functions              # List functions
aws lambda invoke --function-name xxx out.txt

# CloudFormation
aws cloudformation deploy --template-file template.yml --stack-name xxx
aws cloudformation delete-stack --stack-name xxx

# Logs
aws logs tail /aws/lambda/xxx --follow

# Secrets Manager
aws secretsmanager get-secret-value --secret-id xxx
```

---

## Quick Reference: DevOps Tools Comparison

### CI/CD

| AWS Tool | Alternative | Notes |
|----------|-------------|-------|
| CodeCommit | GitHub, GitLab | Git hosting |
| CodeBuild | Jenkins, CircleCI | Build service |
| CodeDeploy | Ansible, Spinnaker | Deployment |
| CodePipeline | Jenkins Pipeline, GitLab CI | Orchestration |

### Infrastructure as Code

| AWS Tool | Alternative | Notes |
|----------|-------------|-------|
| CloudFormation | Terraform, Pulumi | IaC |
| CDK | Terraform CDK | Code-based IaC |
| SAM | Serverless Framework | Serverless IaC |

### Containers

| AWS Tool | Alternative | Notes |
|----------|-------------|-------|
| ECS | Kubernetes, Docker Swarm | Container orchestration |
| EKS | Self-managed K8s, GKE | Managed Kubernetes |
| Fargate | - | Serverless containers |
| ECR | Docker Hub, Harbor | Container registry |

### Monitoring

| AWS Tool | Alternative | Notes |
|----------|-------------|-------|
| CloudWatch | Prometheus, Datadog | Metrics & logs |
| X-Ray | Jaeger, Zipkin | Distributed tracing |
| CloudTrail | - | Audit logs |

---

*Document Created: February 14, 2026*
*For the latest pricing and features, always refer to the official AWS documentation at https://aws.amazon.com/*
*Prices shown are for US East (N. Virginia) region and may vary by region.*
