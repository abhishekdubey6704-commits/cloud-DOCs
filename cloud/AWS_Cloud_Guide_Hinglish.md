# Cloud Computing aur AWS Services ki Complete Guide (Hinglish)

## Cloud Computing Kya Hai?

Cloud computing ek aisi technology hai jisme hum computing services—jaise servers, storage, databases, networking, software, analytics—ko Internet ke through use karte hain. Isko "cloud" bhi bolte hain. Isse faster innovation, flexible resources, aur cost savings milti hai.

Simple bhasha mein: Apna data aur applications doosre ke computers (data centers) pe rakho aur internet ke through access karo. Jaise Netflix pe movie dekhte ho - movie tumhare phone mein nahi hai, cloud mein hai!

### Cloud Computing ke Types

1. **Public Cloud** - Jo services internet pe sabke liye available hain (AWS, Azure, GCP)
2. **Private Cloud** - Jo sirf ek organization ke liye hota hai
3. **Hybrid Cloud** - Public aur Private cloud ka combination

### Cloud Service Models

1. **IaaS (Infrastructure as a Service)** - Virtual machines, storage, networks milta hai
   - Example: EC2 pe apna server banao
2. **PaaS (Platform as a Service)** - Development platforms, databases milti hain
   - Example: Elastic Beanstalk pe code deploy karo
3. **SaaS (Software as a Service)** - Ready-to-use applications milti hain
   - Example: Gmail, Salesforce

---

## Amazon Web Services (AWS) Kya Hai?

AWS duniya ka sabse bada aur popular cloud platform hai. Ye 200+ services provide karta hai jo globally data centers se operate hoti hain. Amazon ne 2006 mein AWS launch kiya tha aur aaj ye market leader hai.

---

## AWS Services ki Complete List

### 1. Compute Services (Computer Resources)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon EC2** | Virtual servers banao cloud mein - jaise apna computer rent pe lena |
| **Amazon EC2 Auto Scaling** | Traffic ke according automatically servers badhao ya ghatao |
| **Amazon Lightsail** | Easy virtual private servers - beginners ke liye best |
| **AWS Lambda** | Serverless computing - bina server manage kiye code chalo |
| **AWS Batch** | Bade batch jobs chalao kisi bhi scale pe |
| **AWS Elastic Beanstalk** | Applications easily deploy aur manage karo |
| **AWS Fargate** | Containers ke liye serverless compute |
| **AWS Outposts** | Apne office mein AWS infrastructure lagao |
| **AWS Serverless Application Repository** | Ready-made serverless apps discover karo |
| **VMware Cloud on AWS** | VMware workloads ko AWS pe migrate karo |
| **AWS Wavelength** | 5G devices ke liye ultra-low latency |
| **AWS Local Zones** | Users ke paas wale zones mein apps chalao |
| **Amazon EC2 Image Builder** | Secure machine images banao aur maintain karo |
| **AWS App Runner** | Containerized web apps easily banao aur chalao |
| **AWS SimSpace Weaver** | Large-scale spatial simulations banao |

### 2. Storage Services (Data Store Karne Ke Liye)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon S3** | Object storage - koi bhi file store karo, kabhi bhi access karo |
| **Amazon S3 Glacier** | Purani files ke liye sasta archive storage |
| **Amazon S3 Glacier Deep Archive** | Sabse sasta archive storage - rarely access karne wali files ke liye |
| **Amazon EBS** | EC2 ke liye block storage - hard drive jaisa |
| **Amazon EFS** | Shared file system - multiple servers ek file system use kar sakte hain |
| **Amazon FSx** | Managed third-party file systems |
| **Amazon FSx for Windows File Server** | Windows compatible file system |
| **Amazon FSx for Lustre** | High-performance file system - ML/HPC ke liye |
| **Amazon FSx for NetApp ONTAP** | Enterprise file system |
| **Amazon FSx for OpenZFS** | OpenZFS compatible file system |
| **AWS Storage Gateway** | On-premises aur cloud storage ko connect karo |
| **AWS Backup** | Centralized backup service - sab kuch ek jagah backup lo |
| **AWS Snow Family** | Physical devices se data transfer karo |
| **AWS Snowcone** | Chhota portable device - edge computing ke liye |
| **AWS Snowball** | Bada device - petabytes data transfer ke liye |
| **AWS Snowmobile** | Truck sized container - exabytes data ke liye! |
| **Amazon File Cache** | Datasets ke liye high-speed cache |

### 3. Database Services (Data Store Karne ke Alag Tarike)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon RDS** | Managed relational databases - MySQL, PostgreSQL, etc. |
| **Amazon Aurora** | AWS ka custom database - MySQL/PostgreSQL se 5x fast |
| **Amazon DynamoDB** | NoSQL database - super fast, automatic scaling |
| **Amazon ElastiCache** | In-memory caching - Redis aur Memcached |
| **Amazon MemoryDB for Redis** | Durable Redis-compatible database |
| **Amazon Neptune** | Graph database - relationships store karne ke liye |
| **Amazon DocumentDB** | MongoDB jaisa document database |
| **Amazon Keyspaces** | Apache Cassandra compatible database |
| **Amazon QLDB** | Ledger database - immutable records ke liye |
| **Amazon Timestream** | Time series data ke liye |
| **Amazon Redshift** | Data warehousing - analytics ke liye |
| **AWS Database Migration Service** | Databases ko AWS pe migrate karo |

### 4. Networking & Content Delivery

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon VPC** | Virtual Private Cloud - apna private network banao AWS mein |
| **Amazon CloudFront** | CDN - content users ke paas cache karo, fast delivery |
| **Amazon Route 53** | DNS service - domain names manage karo |
| **AWS Direct Connect** | Dedicated network line - office se AWS tak |
| **AWS VPN** | Secure VPN connection - internet pe secure tunnel |
| **AWS Transit Gateway** | Multiple VPCs aur networks connect karo |
| **AWS PrivateLink** | AWS services ko privately access karo |
| **Elastic Load Balancing** | Traffic ko multiple servers mein distribute karo |
| **AWS Global Accelerator** | Global users ke liye faster access |
| **AWS App Mesh** | Microservices ke liye networking |
| **AWS Cloud Map** | Services discover karo automatically |
| **Amazon API Gateway** | APIs banao, publish karo, manage karo |
| **AWS Network Firewall** | Network security deploy karo |
| **Amazon VPC Lattice** | Service-to-service connectivity |

### 5. Security, Identity & Compliance (Suraksha aur Pahchaan)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS IAM** | Users aur permissions manage karo |
| **AWS IAM Identity Center** | Single Sign-On (SSO) - ek login, sab access |
| **Amazon Cognito** | User signup/signin apni apps mein |
| **AWS Directory Service** | Active Directory manage karo |
| **AWS Resource Access Manager** | AWS resources share karo accounts ke beech |
| **AWS Organizations** | Multiple AWS accounts manage karo |
| **Amazon GuardDuty** | Intelligent threat detection - hackers pakdo |
| **Amazon Inspector** | Automated security scanning |
| **Amazon Macie** | Sensitive data dhundho aur protect karo |
| **AWS Shield** | DDoS attacks se protection |
| **AWS WAF** | Web Application Firewall - websites protect karo |
| **AWS Firewall Manager** | Centralized security management |
| **AWS Key Management Service** | Encryption keys manage karo |
| **AWS CloudHSM** | Hardware security module - extra secure |
| **AWS Certificate Manager** | SSL/TLS certificates free mein |
| **AWS Secrets Manager** | Passwords aur secrets safely store karo |
| **AWS Security Hub** | Security overview ek jagah dekho |
| **AWS Artifact** | Compliance reports download karo |
| **AWS Audit Manager** | Auditing automate karo |
| **Amazon Detective** | Security issues investigate karo |
| **Amazon Verified Permissions** | Fine-grained permissions |
| **AWS Private Certificate Authority** | Private certificates banao |

### 6. Machine Learning & AI (Artificial Intelligence)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon SageMaker** | ML models banao, train karo, deploy karo |
| **Amazon Bedrock** | Generative AI ke liye foundation models |
| **Amazon Q** | AI-powered assistant - questions ka answer do |
| **Amazon Rekognition** | Images aur videos analyze karo - faces detect karo |
| **Amazon Lex** | Chatbots banao - Alexa jaisa |
| **Amazon Polly** | Text ko speech mein convert karo |
| **Amazon Transcribe** | Speech ko text mein convert karo |
| **Amazon Translate** | Languages translate karo |
| **Amazon Comprehend** | Text se insights nikalo |
| **Amazon Textract** | Documents se text extract karo |
| **Amazon Kendra** | Enterprise search - intelligent search |
| **Amazon Personalize** | Personalized recommendations - Netflix jaisa |
| **Amazon Forecast** | Future predict karo - time series |
| **Amazon Fraud Detector** | Fraud detect karo |
| **Amazon CodeGuru** | Code review automate karo |
| **Amazon DevOps Guru** | ML se operations improve karo |
| **Amazon Lookout for Equipment** | Equipment ki problems detect karo |
| **Amazon Lookout for Metrics** | Anomalies detect karo data mein |
| **Amazon Lookout for Vision** | Product defects dhundho |
| **Amazon Monitron** | Machines monitor karo |
| **Amazon HealthLake** | Health data store aur analyze karo |
| **AWS Panorama** | Edge pe computer vision |
| **AWS DeepComposer** | Music compose karo ML se |
| **AWS DeepLens** | Deep learning camera |
| **AWS DeepRacer** | Autonomous racing car - ML sikho |
| **Amazon Augmented AI** | Human review ML predictions |
| **AWS Inferentia** | ML inference ke liye chip |
| **AWS Trainium** | ML training ke liye chip |
| **Amazon CodeWhisperer** | AI coding assistant - code likhne mein help |

### 7. Analytics (Data Analysis)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon Athena** | S3 mein data pe SQL queries chalao |
| **Amazon EMR** | Big data processing - Hadoop, Spark |
| **Amazon CloudSearch** | Search functionality add karo |
| **Amazon OpenSearch Service** | Search aur analytics - logs, etc. |
| **Amazon Kinesis** | Real-time streaming data process karo |
| **Amazon Kinesis Data Streams** | Streaming data collect karo |
| **Amazon Kinesis Data Firehose** | Streaming data load karo destinations pe |
| **Amazon Kinesis Data Analytics** | Streaming data analyze karo |
| **Amazon Kinesis Video Streams** | Video streams process karo |
| **Amazon Redshift** | Data warehouse - bade data pe analytics |
| **Amazon QuickSight** | Business Intelligence - dashboards banao |
| **AWS Data Pipeline** | Data workflows orchestrate karo |
| **AWS Glue** | ETL service - data prepare karo |
| **AWS Lake Formation** | Data lakes banao easily |
| **Amazon MSK** | Managed Kafka - streaming data |
| **Amazon Data Firehose** | Real-time data loading |
| **AWS Clean Rooms** | Sensitive data pe collaborate karo |
| **Amazon DataZone** | Data management service |
| **Amazon FinSpace** | Financial data manage karo |

### 8. Application Integration (Apps Ko Connect Karo)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon SNS** | Notifications bhejo - push, SMS, email |
| **Amazon SQS** | Message queues - services ke beech messages |
| **Amazon EventBridge** | Event-driven architecture - events route karo |
| **AWS Step Functions** | Workflows coordinate karo |
| **Amazon MQ** | Managed message broker |
| **Amazon AppFlow** | SaaS apps integrate karo |
| **AWS AppSync** | GraphQL APIs banao |

### 9. Developer Tools (Developers Ke Liye)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS CodeCommit** | Git repository - code store karo |
| **AWS CodeBuild** | Code build aur test karo |
| **AWS CodeDeploy** | Deployments automate karo |
| **AWS CodePipeline** | CI/CD pipeline banao |
| **AWS CodeStar** | Complete development environment |
| **AWS Cloud9** | Browser mein code likho - cloud IDE |
| **AWS CloudShell** | Browser mein terminal access |
| **AWS X-Ray** | Applications debug karo, trace karo |
| **AWS CodeArtifact** | Packages manage karo |
| **AWS Fault Injection Simulator** | Chaos engineering - deliberately fail karo |
| **AWS Application Composer** | Visually applications design karo |

### 10. Management & Governance

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS CloudWatch** | Monitoring - metrics, logs, alarms |
| **AWS CloudFormation** | Infrastructure as Code - templates se infrastructure banao |
| **AWS CloudTrail** | API calls track karo - kaun kya kar raha hai |
| **AWS Config** | Resource configurations track karo |
| **AWS OpsWorks** | Configuration management - Chef, Puppet |
| **AWS Service Catalog** | Approved products catalog |
| **AWS Systems Manager** | Operations hub - sab kuch ek jagah |
| **AWS Trusted Advisor** | Best practices follow karo - recommendations |
| **AWS Control Tower** | Multi-account setup karo |
| **AWS License Manager** | Software licenses manage karo |
| **AWS Well-Architected Tool** | Architecture review karo |
| **AWS Personal Health Dashboard** | AWS health status dekho |
| **AWS Managed Grafana** | Grafana dashboards - monitoring |
| **AWS Managed Service for Prometheus** | Prometheus monitoring |
| **AWS Proton** | Container/serverless deployments |
| **AWS Resilience Hub** | Disaster recovery prepare karo |
| **AWS Resource Explorer** | Resources search karo |
| **AWS Resource Groups** | Resources organize karo |
| **Amazon DevOps Guru** | ML-powered operations |

### 11. Containers (Applications Package Karo)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon ECS** | Docker containers chalao |
| **Amazon EKS** | Kubernetes chalao |
| **Amazon ECR** | Container images store karo |
| **AWS Fargate** | Serverless containers - bina servers manage kiye |
| **AWS App Mesh** | Microservices networking |
| **AWS Copilot** | CLI se containers manage karo |
| **Amazon ECS Anywhere** | Apne servers pe ECS chalao |
| **Amazon EKS Anywhere** | On-premises pe Kubernetes |
| **Amazon EKS Distro** | Kubernetes distribution |
| **Red Hat OpenShift on AWS** | Managed OpenShift |

### 12. Serverless (Bina Server Manage Kiye)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS Lambda** | Code chalao bina servers ke |
| **Amazon API Gateway** | APIs create karo aur manage karo |
| **Amazon DynamoDB** | Serverless NoSQL database |
| **Amazon S3** | Object storage |
| **AWS Step Functions** | Serverless workflows |
| **Amazon EventBridge** | Serverless event bus |
| **AWS Fargate** | Serverless containers |
| **Amazon SQS** | Message queuing |
| **Amazon SNS** | Pub/sub messaging |
| **AWS AppSync** | Managed GraphQL |
| **Amazon Cognito** | User authentication |

### 13. Migration & Transfer (Data Aur Apps Move Karo)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS Migration Hub** | Migrations track karo |
| **AWS Application Migration Service** | Apps ko AWS pe migrate karo |
| **AWS Application Discovery Service** | On-premises apps discover karo |
| **AWS Database Migration Service** | Databases migrate karo |
| **AWS DataSync** | Data transfer - fast aur secure |
| **AWS Transfer Family** | SFTP, FTPS, FTP services |
| **AWS Snow Family** | Physical devices se data transfer |
| **AWS Mainframe Modernization** | Mainframes modernize karo |

### 14. Internet of Things (IoT - Devices Connect Karo)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS IoT Core** | Devices ko cloud se connect karo |
| **AWS IoT Greengrass** | Edge pe local compute |
| **AWS IoT Analytics** | IoT data analyze karo |
| **AWS IoT Device Defender** | IoT devices secure karo |
| **AWS IoT Device Management** | Devices manage karo |
| **AWS IoT Events** | Events detect karo aur respond karo |
| **AWS IoT SiteWise** | Industrial data collect karo |
| **AWS IoT TwinMaker** | Digital twins banao |
| **AWS IoT FleetWise** | Vehicle data collect karo |
| **AWS IoT RoboRunner** | Robot fleet manage karo |
| **FreeRTOS** | Microcontrollers ke liye OS |

### 15. Media Services (Audio/Video)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon Elastic Transcoder** | Videos convert karo different formats mein |
| **AWS Elemental MediaConnect** | Video transport - reliable |
| **AWS Elemental MediaConvert** | File-based video transcoding |
| **AWS Elemental MediaLive** | Live video processing |
| **AWS Elemental MediaPackage** | Video packaging |
| **AWS Elemental MediaStore** | Media storage |
| **AWS Elemental MediaTailor** | Personalized video content |
| **Amazon Interactive Video Service** | Live streaming service |
| **Amazon Nimble Studio** | Cloud mein creative studios |

### 16. Game Development (Games Banao)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon GameLift** | Game servers host karo |
| **Amazon Lumberyard** | Game engine - games banane ke liye |
| **AWS GameSparks** | Game backend service |

### 17. AR & VR (Augmented aur Virtual Reality)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon Sumerian** | AR/VR applications banao |

### 18. Robotics

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS RoboMaker** | Robotics applications develop aur deploy karo |

### 19. Satellite

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS Ground Station** | Satellite communication manage karo |

### 20. Quantum Computing

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon Braket** | Quantum computing try karo |

### 21. Blockchain

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon Managed Blockchain** | Blockchain networks banao aur manage karo |
| **Amazon QLDB** | Ledger database - immutable records |

### 22. End User Computing (Users Ke Liye)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon WorkSpaces** | Virtual desktops - cloud mein computer |
| **Amazon WorkSpaces Web** | Browser-based WorkSpaces |
| **Amazon AppStream 2.0** | Applications stream karo |
| **Amazon WorkDocs** | Documents collaborate karo |
| **Amazon WorkLink** | Mobile pe secure access |

### 23. Business Applications

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **Amazon Connect** | Cloud contact center - call center banao |
| **Amazon Pinpoint** | Customer engagement - notifications |
| **Amazon Simple Email Service (SES)** | Emails bhejo large scale pe |
| **Amazon Chime** | Video meetings aur chat |
| **Amazon Chime SDK** | Real-time communications add karo apps mein |
| **Amazon Honeycode** | Bina code ke apps banao |
| **AWS Supply Chain** | Supply chain manage karo |
| **AWS Wickr** | Secure messaging |

### 24. Cost Management (Paisa Bachao)

| Service | Description (Hindi mein) |
|---------|--------------------------|
| **AWS Cost Explorer** | Costs visualize karo |
| **AWS Budgets** | Budgets set karo, alerts lo |
| **AWS Cost and Usage Report** | Detailed cost reports |
| **Reserved Instance Reporting** | Reserved Instances ka usage dekho |
| **Savings Plans** | Flexible pricing - commitment pe discount |
| **AWS Billing Conductor** | Billing customize karo |
| **AWS Compute Optimizer** | Resources optimize karo |
| **AWS Application Cost Profiler** | Per-application costs dekho |

---

## AWS Global Infrastructure

### Regions (30+)
Duniya bhar mein AWS ke data centers hain:
- **US East** - N. Virginia, Ohio
- **US West** - Oregon, N. California
- **Europe** - Ireland, Frankfurt, London, Paris, Stockholm, Milan, Spain, Zurich
- **Asia Pacific** - Singapore, Tokyo, Sydney, Mumbai, Seoul, Hong Kong, Jakarta, Osaka, Melbourne, Hyderabad
- **South America** - São Paulo
- **Middle East** - Bahrain, UAE
- **Africa** - Cape Town
- **Canada** - Central, Calgary
- **GovCloud** - US Government ke liye

### Availability Zones (AZs)
- Har region mein multiple isolated locations
- Low-latency links se connected
- High availability ke liye different AZs use karo

### Edge Locations (400+)
- CloudFront CDN ke liye
- Major cities mein content cache hota hai
- Users ko fast delivery

### Local Zones
- Users ke paas latency-sensitive apps chalao

---

## AWS Pricing Models (Paisa Kaise Lagta Hai)

1. **On-Demand** - Use karo, pay karo - no commitment
2. **Reserved Instances** - 1 ya 3 saal commitment pe 75% tak discount
3. **Spot Instances** - Unused capacity pe bid karo - 90% tak discount (but terminate ho sakta hai)
4. **Savings Plans** - Flexible pricing with commitment
5. **Dedicated Hosts** - Apne liye dedicated physical servers
6. **Free Tier** - 12 months free ya always free services

---

## AWS Certifications

Career banane ke liye AWS certifications important hain:

| Level | Certifications |
|-------|---------------|
| **Foundational** | Cloud Practitioner - beginners ke liye |
| **Associate** | Solutions Architect, Developer, SysOps Administrator |
| **Professional** | Solutions Architect Professional, DevOps Engineer |
| **Specialty** | Advanced Networking, Security, Database, Machine Learning, Data Analytics, SAP on AWS |

---

## Best Practices (Sahi Tarika)

1. **Security** - IAM use karo, MFA enable karo, data encrypt karo
2. **Reliability** - Multiple AZs mein deploy karo, backups lo
3. **Performance** - Right-sizing karo, caching use karo, CDN lagao
4. **Cost Optimization** - Reserved Instances lo, auto-scaling enable karo
5. **Operational Excellence** - Automation karo, monitoring lagao

---

## Cloud Computing Ke Fayde

1. **Cost Savings** - Upfront cost nahi, use ke hisaab se pay karo
2. **Scalability** - Traffic badhne pe resources automatically scale ho
3. **Flexibility** - Kahi bhi, kabhi bhi access karo
4. **Speed** - Minutes mein resources launch karo
5. **Security** - World-class security infrastructure
6. **Reliability** - High availability, backups automatic
7. **Innovation** - New services try karo easily

---

## Kaise Start Karein?

1. **AWS Free Tier** signup karo - https://aws.amazon.com/free
2. **Basic services sikho** - EC2, S3, RDS, Lambda
3. **Hands-on practice** karo - projects banao
4. **AWS Documentation** padho
5. **Certifications lo** - Cloud Practitioner se shuru karo

---

*Document Created: February 14, 2026*
*Note: AWS services regularly update hoti hain. Latest information ke liye official AWS documentation check karo.*

---

## DevOps Engineer Practice (Hands-On Projects)

DevOps engineer banne ke liye hands-on practice bahut zaroori hai. Neeche kuch practical exercises aur projects hain jo tumhe real-world skills denge:

### Level 1: Beginner Projects (Shuruwat)

#### Project 1: Basic CI/CD Pipeline Banao
**Objective:** Simple application ke liye automated deployment setup karo

**Steps:**
1. GitHub pe ek sample Node.js/Python app create karo
2. AWS CodeCommit mein repository clone karo
3. AWS CodeBuild se build configuration likho (`buildspec.yml`)
4. AWS CodeDeploy se EC2 pe deploy karo
5. AWS CodePipeline se sab connect karo

**Skills:** Git, CodePipeline, CodeBuild, CodeDeploy, EC2

```yaml
# buildspec.yml example
version: 0.2
phases:
  install:
    runtime-versions:
      nodejs: 18
  pre_build:
    commands:
      - npm install
  build:
    commands:
      - npm run build
  post_build:
    commands:
      - echo "Build completed on `date`"
artifacts:
  files:
    - '**/*'
```

#### Project 2: Infrastructure as Code (IaC) with CloudFormation
**Objective:** CloudFormation se infrastructure automate karo

**Steps:**
1. VPC, Subnets, Internet Gateway ka template likho
2. EC2 instance launch karo with Security Groups
3. RDS database setup karo
4. S3 bucket create karo
5. Stack create karo aur test karo

**Skills:** CloudFormation, YAML/JSON, VPC, EC2, RDS

```yaml
# Simple CloudFormation Template
AWSTemplateFormatVersion: '2010-09-09'
Description: 'DevOps Practice - Basic Infrastructure'

Resources:
  MyVPC:
    Type: AWS::EC2::VPC
    Properties:
      CidrBlock: 10.0.0.0/16
      EnableDnsHostnames: true
      Tags:
        - Key: Name
          Value: DevOps-Practice-VPC

  MyEC2Instance:
    Type: AWS::EC2::Instance
    Properties:
      InstanceType: t2.micro
      ImageId: ami-0abcdef1234567890
      Tags:
        - Key: Name
          Value: DevOps-Practice-Server
```

#### Project 3: Monitoring & Alerting Setup
**Objective:** CloudWatch se complete monitoring lagao

**Steps:**
1. EC2 instance pe CloudWatch Agent install karo
2. Custom metrics create karo (Memory, Disk usage)
3. CloudWatch Dashboards banao
4. Alarms set karo (CPU > 80%, Disk > 90%)
5. SNS notifications configure karo

**Skills:** CloudWatch, SNS, EC2, Metrics, Alarms

---

### Level 2: Intermediate Projects (Agle Level)

#### Project 4: Containerized Application Deployment
**Objective:** Docker containers ko ECS pe deploy karo

**Steps:**
1. Application ko Dockerize karo
2. ECR (Elastic Container Registry) pe image push karo
3. ECS Cluster create karo
4. Task Definition likho
5. Service create karo with Load Balancer
6. Auto-scaling configure karo

**Skills:** Docker, ECR, ECS, ALB, Auto-scaling

```dockerfile
# Dockerfile example
FROM node:18-alpine
WORKDIR /app
COPY package*.json ./
RUN npm install --production
COPY . .
EXPOSE 3000
CMD ["node", "server.js"]
```

```bash
# Commands for ECR
aws ecr get-login-password --region ap-south-1 | docker login --username AWS --password-stdin <account-id>.dkr.ecr.ap-south-1.amazonaws.com
docker build -t my-app .
docker tag my-app:latest <account-id>.dkr.ecr.ap-south-1.amazonaws.com/my-app:latest
docker push <account-id>.dkr.ecr.ap-south-1.amazonaws.com/my-app:latest
```

#### Project 5: Kubernetes on AWS (EKS)
**Objective:** EKS cluster setup karo aur applications deploy karo

**Steps:**
1. eksctl se EKS cluster create karo
2. kubectl configure karo
3. Kubernetes manifests likho (Deployment, Service, Ingress)
4. Helm charts use karo
5. Horizontal Pod Autoscaler setup karo
6. AWS Load Balancer Controller install karo

**Skills:** Kubernetes, EKS, kubectl, Helm, eksctl

```yaml
# Kubernetes Deployment
apiVersion: apps/v1
kind: Deployment
metadata:
  name: my-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: my-app
  template:
    metadata:
      labels:
        app: my-app
    spec:
      containers:
      - name: my-app
        image: <account-id>.dkr.ecr.ap-south-1.amazonaws.com/my-app:latest
        ports:
        - containerPort: 3000
        resources:
          limits:
            cpu: "500m"
            memory: "256Mi"
```

#### Project 6: Serverless CI/CD Pipeline
**Objective:** Lambda ke liye complete CI/CD setup karo

**Steps:**
1. AWS SAM (Serverless Application Model) use karo
2. Lambda function likho
3. API Gateway configure karo
4. SAM template create karo
5. CodePipeline se automate karo
6. Multiple environments (dev, staging, prod) setup karo

**Skills:** Lambda, SAM, API Gateway, CodePipeline, CloudFormation

```yaml
# SAM Template
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31
Description: 'Serverless Application'

Resources:
  MyFunction:
    Type: AWS::Serverless::Function
    Properties:
      Handler: index.handler
      Runtime: nodejs18.x
      Events:
        Api:
          Type: Api
          Properties:
            Path: /hello
            Method: get
```

---

### Level 3: Advanced Projects (Pro Level)

#### Project 7: Multi-Account CI/CD with AWS Organizations
**Objective:** Enterprise-level multi-account deployment pipeline

**Steps:**
1. AWS Organizations setup karo
2. Dev, Staging, Prod accounts create karo
3. Cross-account IAM roles configure karo
4. CodePipeline se multi-account deploy karo
5. AWS Control Tower se governance lagao

**Skills:** Organizations, Control Tower, Cross-account IAM, CodePipeline

#### Project 8: GitOps with ArgoCD on EKS
**Objective:** GitOps workflow implement karo

**Steps:**
1. EKS cluster ready karo
2. ArgoCD install karo
3. Git repository structure banao
4. ArgoCD applications configure karo
5. Automatic sync enable karo
6. Rollback strategies implement karo

**Skills:** GitOps, ArgoCD, EKS, Kubernetes, Git

#### Project 9: Complete Observability Stack
**Objective:** Full observability platform setup karo

**Steps:**
1. Amazon Managed Grafana setup karo
2. Amazon Managed Prometheus configure karo
3. AWS Distro for OpenTelemetry implement karo
4. X-Ray tracing enable karo
5. Log aggregation with CloudWatch Logs Insights
6. Custom dashboards aur alerts banao

**Skills:** Grafana, Prometheus, OpenTelemetry, X-Ray, CloudWatch

#### Project 10: Disaster Recovery Setup
**Objective:** Multi-region DR solution implement karo

**Steps:**
1. Primary region mein complete infrastructure deploy karo
2. Secondary region mein standby setup karo
3. RDS cross-region read replicas configure karo
4. S3 cross-region replication enable karo
5. Route 53 health checks aur failover routing setup karo
6. Automated failover scripts likho

**Skills:** Multi-region, Route 53, RDS, S3, DR strategies

---

### DevOps Tools Practice Checklist

| Tool | Kya Sikhna Hai | Practice Karo |
|------|----------------|---------------|
| **Terraform** | IaC - multi-cloud | AWS resources Terraform se banao |
| **Ansible** | Configuration Management | EC2 configure karo playbooks se |
| **Jenkins** | CI/CD | Jenkins server setup karo, pipelines banao |
| **Docker** | Containerization | Apps Dockerize karo, compose use karo |
| **Kubernetes** | Orchestration | Local minikube + EKS pe practice |
| **Git** | Version Control | Branching strategies, GitFlow sikho |
| **Linux** | OS | Commands, scripting, permissions |
| **Python/Bash** | Scripting | Automation scripts likho |
| **Prometheus** | Monitoring | Metrics collect karo, alerting rules |
| **Grafana** | Visualization | Dashboards banao |

---

### Daily Practice Tasks (Roz Karo)

**Week 1-2: Fundamentals**
- [ ] AWS Free Tier account banao
- [ ] EC2 launch karo, SSH connect karo
- [ ] S3 buckets banao, files upload karo
- [ ] VPC from scratch banao
- [ ] IAM users, groups, policies create karo

**Week 3-4: CI/CD Basics**
- [ ] CodeCommit repository banao
- [ ] CodeBuild project setup karo
- [ ] Simple CodePipeline banao
- [ ] CloudWatch logs check karo
- [ ] SNS notifications configure karo

**Week 5-6: Containers**
- [ ] Docker install karo, images banao
- [ ] ECR pe push karo
- [ ] ECS cluster banao
- [ ] Fargate task chalao
- [ ] Load balancer attach karo

**Week 7-8: Kubernetes**
- [ ] minikube local pe chalao
- [ ] kubectl commands sikho
- [ ] EKS cluster create karo
- [ ] Deployments, Services create karo
- [ ] Ingress configure karo

**Week 9-10: IaC & Automation**
- [ ] CloudFormation templates likho
- [ ] Terraform basics sikho
- [ ] Ansible playbooks likho
- [ ] Lambda functions banao
- [ ] Systems Manager use karo

**Week 11-12: Advanced**
- [ ] Multi-environment setup karo
- [ ] Complete monitoring lagao
- [ ] Security best practices implement karo
- [ ] Cost optimization karo
- [ ] Documentation likho

---

### Interview Ke Liye Important Topics

1. **CI/CD Concepts** - Pipeline stages, blue-green deployment, canary
2. **Containers** - Docker commands, Kubernetes architecture
3. **IaC** - CloudFormation vs Terraform, state management
4. **Monitoring** - Metrics vs Logs, alerting strategies
5. **Security** - IAM best practices, secrets management
6. **Networking** - VPC, subnets, security groups, NACLs
7. **Scripting** - Bash, Python automation examples
8. **Troubleshooting** - Log analysis, debugging methodologies

---

### Useful Commands Cheat Sheet

```bash
# AWS CLI Basics
aws configure                                    # Credentials setup karo
aws s3 ls                                        # S3 buckets list karo
aws ec2 describe-instances                       # EC2 instances dekho
aws ecs list-clusters                            # ECS clusters dekho

# Docker Commands
docker build -t myapp .                          # Image banao
docker run -d -p 80:80 myapp                     # Container chalao
docker ps                                        # Running containers dekho
docker logs <container-id>                       # Logs dekho

# Kubernetes Commands
kubectl get pods                                 # Pods dekho
kubectl apply -f deployment.yaml                 # Apply karo
kubectl logs <pod-name>                          # Pod logs dekho
kubectl describe pod <pod-name>                  # Details dekho
kubectl exec -it <pod-name> -- /bin/sh          # Pod mein jao

# Terraform Commands
terraform init                                   # Initialize karo
terraform plan                                   # Changes dekho
terraform apply                                  # Apply karo
terraform destroy                                # Destroy karo

# Git Commands
git clone <repo>                                 # Clone karo
git checkout -b feature/new-feature             # Branch banao
git add . && git commit -m "message"            # Commit karo
git push origin feature/new-feature             # Push karo
```

---

## Quick Summary (Jaldi Samjho)

| Category | Popular Services |
|----------|-----------------|
| **Compute** | EC2, Lambda, Fargate |
| **Storage** | S3, EBS, EFS |
| **Database** | RDS, DynamoDB, Aurora |
| **Networking** | VPC, CloudFront, Route 53 |
| **Security** | IAM, GuardDuty, WAF |
| **ML/AI** | SageMaker, Bedrock, Rekognition |
| **Analytics** | Athena, Redshift, QuickSight |
| **DevOps** | CodePipeline, CloudFormation, CloudWatch |

---

**Yaad Rakho:**
- Cloud = Internet pe resources
- AWS = Amazon ka cloud platform
- Services = Tools jo problems solve karte hain
- Pay-as-you-go = Use karo, tab pay karo
