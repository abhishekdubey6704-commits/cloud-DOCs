# Complete Guide to Cloud Computing & AWS Services

## What is Cloud Computing?

Cloud computing is the delivery of computing services—including servers, storage, databases, networking, software, analytics, and intelligence—over the Internet ("the cloud") to offer faster innovation, flexible resources, and economies of scale.

### Types of Cloud Computing

1. **Public Cloud** - Services offered over the public internet (AWS, Azure, GCP)
2. **Private Cloud** - Cloud infrastructure operated solely for a single organization
3. **Hybrid Cloud** - Combination of public and private clouds

### Cloud Service Models

1. **IaaS (Infrastructure as a Service)** - Virtual machines, storage, networks
2. **PaaS (Platform as a Service)** - Development platforms, databases
3. **SaaS (Software as a Service)** - Ready-to-use applications

---

## Amazon Web Services (AWS)

AWS is the world's most comprehensive and broadly adopted cloud platform, offering over 200 fully featured services from data centers globally.

---

## Complete List of AWS Services

### 1. Compute Services

| Service | Description |
|---------|-------------|
| **Amazon EC2** | Elastic Compute Cloud - Virtual servers in the cloud |
| **Amazon EC2 Auto Scaling** | Automatically scale EC2 capacity |
| **Amazon Lightsail** | Easy-to-use virtual private servers |
| **AWS Lambda** | Serverless compute - Run code without servers |
| **AWS Batch** | Batch computing at any scale |
| **AWS Elastic Beanstalk** | Deploy and manage applications |
| **AWS Fargate** | Serverless compute for containers |
| **AWS Outposts** | Run AWS infrastructure on-premises |
| **AWS Serverless Application Repository** | Discover, deploy, publish serverless apps |
| **VMware Cloud on AWS** | Migrate VMware workloads to AWS |
| **AWS Wavelength** | Ultra-low latency for 5G devices |
| **AWS Local Zones** | Run latency-sensitive applications |
| **Amazon EC2 Image Builder** | Build and maintain secure images |
| **AWS App Runner** | Build and run containerized web apps |
| **AWS SimSpace Weaver** | Build dynamic, large-scale spatial simulations |

### 2. Storage Services

| Service | Description |
|---------|-------------|
| **Amazon S3** | Simple Storage Service - Object storage |
| **Amazon S3 Glacier** | Low-cost archive storage |
| **Amazon S3 Glacier Deep Archive** | Lowest cost archive storage |
| **Amazon EBS** | Elastic Block Store - Block storage for EC2 |
| **Amazon EFS** | Elastic File System - Managed file storage |
| **Amazon FSx** | Fully managed third-party file systems |
| **Amazon FSx for Windows File Server** | Windows file system |
| **Amazon FSx for Lustre** | High-performance file system |
| **Amazon FSx for NetApp ONTAP** | NetApp ONTAP file system |
| **Amazon FSx for OpenZFS** | OpenZFS file system |
| **AWS Storage Gateway** | Hybrid cloud storage |
| **AWS Backup** | Centralized backup service |
| **AWS Snow Family** | Physical devices for data transfer |
| **AWS Snowcone** | Small, portable edge computing |
| **AWS Snowball** | Petabyte-scale data transport |
| **AWS Snowmobile** | Exabyte-scale data transfer |
| **Amazon File Cache** | High-speed cache for datasets |

### 3. Database Services

| Service | Description |
|---------|-------------|
| **Amazon RDS** | Relational Database Service |
| **Amazon Aurora** | MySQL and PostgreSQL compatible |
| **Amazon DynamoDB** | NoSQL key-value database |
| **Amazon ElastiCache** | In-memory caching (Redis, Memcached) |
| **Amazon MemoryDB for Redis** | Redis-compatible durable database |
| **Amazon Neptune** | Graph database |
| **Amazon DocumentDB** | MongoDB-compatible document database |
| **Amazon Keyspaces** | Apache Cassandra-compatible |
| **Amazon QLDB** | Quantum Ledger Database |
| **Amazon Timestream** | Time series database |
| **Amazon Redshift** | Data warehousing |
| **AWS Database Migration Service** | Migrate databases to AWS |

### 4. Networking & Content Delivery

| Service | Description |
|---------|-------------|
| **Amazon VPC** | Virtual Private Cloud |
| **Amazon CloudFront** | Content Delivery Network (CDN) |
| **Amazon Route 53** | Domain Name System (DNS) |
| **AWS Direct Connect** | Dedicated network connection |
| **AWS VPN** | Virtual Private Network |
| **AWS Transit Gateway** | Connect VPCs and on-premises networks |
| **AWS PrivateLink** | Private connectivity to AWS services |
| **Elastic Load Balancing** | Distribute incoming traffic |
| **AWS Global Accelerator** | Improve application availability |
| **AWS App Mesh** | Application-level networking |
| **AWS Cloud Map** | Service discovery |
| **Amazon API Gateway** | Create, publish, maintain APIs |
| **AWS Network Firewall** | Deploy network security |
| **Amazon VPC Lattice** | Service-to-service connectivity |

### 5. Security, Identity & Compliance

| Service | Description |
|---------|-------------|
| **AWS IAM** | Identity and Access Management |
| **AWS IAM Identity Center** | Single sign-on (SSO) |
| **Amazon Cognito** | User identity and data synchronization |
| **AWS Directory Service** | Managed Active Directory |
| **AWS Resource Access Manager** | Share AWS resources |
| **AWS Organizations** | Central governance for AWS accounts |
| **Amazon GuardDuty** | Intelligent threat detection |
| **Amazon Inspector** | Automated security assessment |
| **Amazon Macie** | Discover and protect sensitive data |
| **AWS Shield** | DDoS protection |
| **AWS WAF** | Web Application Firewall |
| **AWS Firewall Manager** | Central security management |
| **AWS Key Management Service** | Create and manage encryption keys |
| **AWS CloudHSM** | Hardware security module |
| **AWS Certificate Manager** | SSL/TLS certificates |
| **AWS Secrets Manager** | Rotate and manage secrets |
| **AWS Security Hub** | Unified security and compliance |
| **AWS Artifact** | Compliance reports |
| **AWS Audit Manager** | Audit AWS usage |
| **Amazon Detective** | Investigate security issues |
| **Amazon Verified Permissions** | Fine-grained permissions |
| **AWS Private Certificate Authority** | Private CA service |

### 6. Machine Learning & AI

| Service | Description |
|---------|-------------|
| **Amazon SageMaker** | Build, train, deploy ML models |
| **Amazon Bedrock** | Foundation models for generative AI |
| **Amazon Q** | AI-powered assistant |
| **Amazon Rekognition** | Image and video analysis |
| **Amazon Lex** | Build conversational interfaces |
| **Amazon Polly** | Text-to-speech |
| **Amazon Transcribe** | Speech-to-text |
| **Amazon Translate** | Language translation |
| **Amazon Comprehend** | Natural language processing |
| **Amazon Textract** | Extract text from documents |
| **Amazon Kendra** | Intelligent enterprise search |
| **Amazon Personalize** | Real-time personalization |
| **Amazon Forecast** | Time-series forecasting |
| **Amazon Fraud Detector** | Detect online fraud |
| **Amazon CodeGuru** | Automated code reviews |
| **Amazon DevOps Guru** | ML-powered operations |
| **Amazon Lookout for Equipment** | Detect equipment abnormalities |
| **Amazon Lookout for Metrics** | Detect anomalies in metrics |
| **Amazon Lookout for Vision** | Spot product defects |
| **Amazon Monitron** | Equipment monitoring |
| **Amazon HealthLake** | Store and analyze health data |
| **AWS Panorama** | Computer vision at the edge |
| **AWS DeepComposer** | ML-enabled musical keyboard |
| **AWS DeepLens** | Deep learning enabled video camera |
| **AWS DeepRacer** | Autonomous 1/18th scale race car |
| **Amazon Augmented AI** | Human review of ML predictions |
| **AWS Inferentia** | Machine learning inference chip |
| **AWS Trainium** | ML training chip |
| **Amazon CodeWhisperer** | AI coding companion |

### 7. Analytics

| Service | Description |
|---------|-------------|
| **Amazon Athena** | Query data in S3 using SQL |
| **Amazon EMR** | Elastic MapReduce - Big data processing |
| **Amazon CloudSearch** | Managed search service |
| **Amazon OpenSearch Service** | Search and analytics |
| **Amazon Kinesis** | Real-time streaming data |
| **Amazon Kinesis Data Streams** | Collect streaming data |
| **Amazon Kinesis Data Firehose** | Load streaming data |
| **Amazon Kinesis Data Analytics** | Analyze streaming data |
| **Amazon Kinesis Video Streams** | Process video streams |
| **Amazon Redshift** | Data warehouse |
| **Amazon QuickSight** | Business intelligence |
| **AWS Data Pipeline** | Data workflow orchestration |
| **AWS Glue** | ETL service |
| **AWS Lake Formation** | Build secure data lakes |
| **Amazon MSK** | Managed Streaming for Apache Kafka |
| **Amazon Data Firehose** | Load real-time streaming data |
| **AWS Clean Rooms** | Collaborate on sensitive data |
| **Amazon DataZone** | Data management service |
| **Amazon FinSpace** | Financial data management |

### 8. Application Integration

| Service | Description |
|---------|-------------|
| **Amazon SNS** | Simple Notification Service |
| **Amazon SQS** | Simple Queue Service |
| **Amazon EventBridge** | Serverless event bus |
| **AWS Step Functions** | Coordinate distributed applications |
| **Amazon MQ** | Managed message broker |
| **Amazon AppFlow** | SaaS application integration |
| **AWS AppSync** | GraphQL APIs |

### 9. Developer Tools

| Service | Description |
|---------|-------------|
| **AWS CodeCommit** | Source control service |
| **AWS CodeBuild** | Build and test code |
| **AWS CodeDeploy** | Automate code deployments |
| **AWS CodePipeline** | Continuous delivery |
| **AWS CodeStar** | Develop, build, deploy applications |
| **AWS Cloud9** | Cloud-based IDE |
| **AWS CloudShell** | Browser-based shell |
| **AWS X-Ray** | Analyze and debug applications |
| **AWS CodeArtifact** | Artifact management |
| **AWS Fault Injection Simulator** | Chaos engineering |
| **AWS Application Composer** | Visually design applications |

### 10. Management & Governance

| Service | Description |
|---------|-------------|
| **AWS CloudWatch** | Monitoring and observability |
| **AWS CloudFormation** | Infrastructure as code |
| **AWS CloudTrail** | Track user activity |
| **AWS Config** | Track resource configurations |
| **AWS OpsWorks** | Configuration management |
| **AWS Service Catalog** | Manage catalogs of IT services |
| **AWS Systems Manager** | Operations hub |
| **AWS Trusted Advisor** | Best practice recommendations |
| **AWS Control Tower** | Set up multi-account environment |
| **AWS License Manager** | Manage software licenses |
| **AWS Well-Architected Tool** | Review workloads |
| **AWS Personal Health Dashboard** | Personalized AWS health info |
| **AWS Managed Grafana** | Fully managed Grafana |
| **AWS Managed Service for Prometheus** | Prometheus monitoring |
| **AWS Proton** | Automate container and serverless deployments |
| **AWS Resilience Hub** | Prepare for disruptions |
| **AWS Resource Explorer** | Search and discover resources |
| **AWS Resource Groups** | Organize AWS resources |
| **Amazon DevOps Guru** | ML-powered operations |

### 11. Containers

| Service | Description |
|---------|-------------|
| **Amazon ECS** | Elastic Container Service |
| **Amazon EKS** | Elastic Kubernetes Service |
| **Amazon ECR** | Elastic Container Registry |
| **AWS Fargate** | Serverless containers |
| **AWS App Mesh** | Application-level networking |
| **AWS Copilot** | CLI for containerized apps |
| **Amazon ECS Anywhere** | Run containers on your infrastructure |
| **Amazon EKS Anywhere** | Create Kubernetes clusters on-premises |
| **Amazon EKS Distro** | Kubernetes distribution |
| **Red Hat OpenShift on AWS** | Managed OpenShift |

### 12. Serverless

| Service | Description |
|---------|-------------|
| **AWS Lambda** | Run code without servers |
| **Amazon API Gateway** | Create and manage APIs |
| **Amazon DynamoDB** | Serverless NoSQL database |
| **Amazon S3** | Object storage |
| **AWS Step Functions** | Serverless orchestration |
| **Amazon EventBridge** | Serverless event bus |
| **AWS Fargate** | Serverless containers |
| **Amazon SQS** | Message queuing |
| **Amazon SNS** | Pub/sub messaging |
| **AWS AppSync** | Managed GraphQL |
| **Amazon Cognito** | User authentication |

### 13. Migration & Transfer

| Service | Description |
|---------|-------------|
| **AWS Migration Hub** | Track migrations |
| **AWS Application Migration Service** | Lift and shift migration |
| **AWS Application Discovery Service** | Discover on-premises applications |
| **AWS Database Migration Service** | Migrate databases |
| **AWS DataSync** | Data transfer service |
| **AWS Transfer Family** | SFTP, FTPS, FTP services |
| **AWS Snow Family** | Physical data transport |
| **AWS Mainframe Modernization** | Modernize mainframe workloads |

### 14. Internet of Things (IoT)

| Service | Description |
|---------|-------------|
| **AWS IoT Core** | Connect devices to the cloud |
| **AWS IoT Greengrass** | Local compute for IoT |
| **AWS IoT Analytics** | Analytics for IoT |
| **AWS IoT Device Defender** | Security for IoT devices |
| **AWS IoT Device Management** | Manage IoT devices |
| **AWS IoT Events** | Detect and respond to events |
| **AWS IoT SiteWise** | Collect and analyze industrial data |
| **AWS IoT TwinMaker** | Create digital twins |
| **AWS IoT FleetWise** | Collect vehicle data |
| **AWS IoT RoboRunner** | Robot fleet management |
| **FreeRTOS** | Operating system for microcontrollers |

### 15. Media Services

| Service | Description |
|---------|-------------|
| **Amazon Elastic Transcoder** | Media transcoding |
| **AWS Elemental MediaConnect** | Reliable video transport |
| **AWS Elemental MediaConvert** | File-based video transcoding |
| **AWS Elemental MediaLive** | Live video processing |
| **AWS Elemental MediaPackage** | Video origination and packaging |
| **AWS Elemental MediaStore** | Media storage service |
| **AWS Elemental MediaTailor** | Personalize video content |
| **Amazon Interactive Video Service** | Managed live streaming |
| **Amazon Nimble Studio** | Creative studios in the cloud |

### 16. Game Development

| Service | Description |
|---------|-------------|
| **Amazon GameLift** | Game server hosting |
| **Amazon Lumberyard** | Game engine |
| **AWS GameSparks** | Game backend service |

### 17. AR & VR

| Service | Description |
|---------|-------------|
| **Amazon Sumerian** | Create AR/VR applications |

### 18. Robotics

| Service | Description |
|---------|-------------|
| **AWS RoboMaker** | Develop and deploy robotics applications |

### 19. Satellite

| Service | Description |
|---------|-------------|
| **AWS Ground Station** | Satellite communication |

### 20. Quantum Computing

| Service | Description |
|---------|-------------|
| **Amazon Braket** | Quantum computing service |

### 21. Blockchain

| Service | Description |
|---------|-------------|
| **Amazon Managed Blockchain** | Create and manage blockchain networks |
| **Amazon QLDB** | Quantum Ledger Database |

### 22. End User Computing

| Service | Description |
|---------|-------------|
| **Amazon WorkSpaces** | Virtual desktops |
| **Amazon WorkSpaces Web** | Browser-based WorkSpaces |
| **Amazon AppStream 2.0** | Application streaming |
| **Amazon WorkDocs** | Document collaboration |
| **Amazon WorkLink** | Secure mobile access |

### 23. Business Applications

| Service | Description |
|---------|-------------|
| **Amazon Connect** | Cloud contact center |
| **Amazon Pinpoint** | Customer engagement |
| **Amazon Simple Email Service (SES)** | Email sending |
| **Amazon Chime** | Communications service |
| **Amazon Chime SDK** | Real-time communications |
| **Amazon Honeycode** | Build apps without code |
| **AWS Supply Chain** | Supply chain management |
| **AWS Wickr** | Secure messaging |

### 24. Customer Engagement

| Service | Description |
|---------|-------------|
| **Amazon Connect** | Cloud contact center |
| **Amazon Pinpoint** | Multi-channel engagement |
| **Amazon SES** | Email service |
| **AWS IQ** | Connect with AWS experts |
| **AWS Managed Services** | Infrastructure operations |
| **AWS Support** | Technical support |

### 25. Cost Management

| Service | Description |
|---------|-------------|
| **AWS Cost Explorer** | Visualize costs |
| **AWS Budgets** | Set custom budgets |
| **AWS Cost and Usage Report** | Detailed cost reports |
| **Reserved Instance Reporting** | RI utilization reports |
| **Savings Plans** | Flexible pricing model |
| **AWS Billing Conductor** | Customize billing |
| **AWS Compute Optimizer** | Optimize compute resources |
| **AWS Application Cost Profiler** | Cost analysis for applications |

---

## AWS Global Infrastructure

### Regions (30+)
- US East (N. Virginia, Ohio)
- US West (Oregon, N. California)
- Europe (Ireland, Frankfurt, London, Paris, Stockholm, Milan, Spain, Zurich)
- Asia Pacific (Singapore, Tokyo, Sydney, Mumbai, Seoul, Hong Kong, Jakarta, Osaka, Melbourne, Hyderabad)
- South America (São Paulo)
- Middle East (Bahrain, UAE)
- Africa (Cape Town)
- Canada (Central, Calgary)
- GovCloud (US-East, US-West)

### Availability Zones
- Multiple isolated locations within each region
- Connected through low-latency links

### Edge Locations (400+)
- Content delivery through CloudFront
- Located in major cities worldwide

### Local Zones
- Run latency-sensitive applications closer to end users

---

## AWS Pricing Models

1. **On-Demand** - Pay as you go
2. **Reserved Instances** - 1 or 3-year commitment (up to 75% discount)
3. **Spot Instances** - Bid on unused capacity (up to 90% discount)
4. **Savings Plans** - Flexible pricing with commitment
5. **Dedicated Hosts** - Physical servers dedicated to you
6. **Free Tier** - Free usage for 12 months or always free

---

## AWS Certifications

| Level | Certifications |
|-------|---------------|
| **Foundational** | Cloud Practitioner |
| **Associate** | Solutions Architect, Developer, SysOps Administrator |
| **Professional** | Solutions Architect Professional, DevOps Engineer |
| **Specialty** | Advanced Networking, Security, Database, Machine Learning, Data Analytics, SAP on AWS |

---

## Best Practices

1. **Security** - Use IAM, MFA, encrypt data
2. **Reliability** - Multi-AZ deployments, backups
3. **Performance** - Right-sizing, caching, CDN
4. **Cost Optimization** - Reserved instances, auto-scaling
5. **Operational Excellence** - Automation, monitoring

---

*Document Created: February 14, 2026*
*AWS services are continuously updated. Please refer to official AWS documentation for the latest information.*
