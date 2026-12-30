# Cloud Study Guide: AWS, Azure and GCP

Use this with the question bank: study a chapter, then answer that section's questions aloud before reading the answers.

## Contents
1. Study plan
2. Cloud fundamentals
3. Networking
4. Identity and security
5. Compute
6. Storage
7. Databases and analytics
8. Messaging and integration
9. AWS essentials
10. Azure essentials
11. Google Cloud essentials
12. Containers and Kubernetes
13. Infrastructure as code and CI/CD
14. Reliability and observability
15. Cost management
16. Migration
17. AI services
18. Architecture case studies
19. Troubleshooting
20. Hands-on labs
21. Interview technique and revision sheet

---

## 1. Study plan (8 weeks)

| Week | Topics (chapters) | Practice |
|---|---|---|
| 1 | Fundamentals, networking (2, 3) | Draw a VPC from memory |
| 2 | Identity, compute (4, 5) | Labs 1 and 2 |
| 3 | Storage, databases, messaging (6–8) | Lab 3 |
| 4 | Your primary cloud (9, 10 or 11) | Its question section |
| 5 | The other two clouds | Service mapping tables |
| 6 | Kubernetes, IaC, CI/CD (12, 13) | Labs 4 and 5 |
| 7 | Reliability, cost, migration, AI (14–17) | Lab 6 |
| 8 | Case studies, troubleshooting (18–21) | Mock interviews |

Go deep on one cloud and learn the other two by comparison.

---

## 2. Cloud fundamentals

### Service models
| Layer | On-premises | IaaS | PaaS | SaaS |
|---|---|---|---|---|
| Data and access | You | You | You | You |
| Application | You | You | You | Provider |
| Runtime and OS | You | You | Provider | Provider |
| Virtualization and hardware | You | Provider | Provider | Provider |

### Global infrastructure
- **Region:** a geographic area. Choose it by latency, compliance, service availability and price.
- **Availability zone:** isolated data center capacity within a region. Spread production across zones.
- **Edge location:** caching and network entry near users.

### Availability
| Availability | Downtime per 30 days | Per year |
|---|---|---|
| 99% | 7.2 hours | 3.65 days |
| 99.9% | 43 minutes | 8.8 hours |
| 99.99% | 4.3 minutes | 53 minutes |
| 99.999% | 26 seconds | 5.3 minutes |

Components in series multiply: 99.9% × 99.9% ≈ 99.8%. Redundant independent components improve it: two at 99% give 1 − 0.01² = 99.99%.

### Disaster recovery
| Strategy | What runs in the second region | Cost | Recovery |
|---|---|---|---|
| Backup and restore | Backups only | Lowest | Hours |
| Pilot light | Core data replication | Low | Tens of minutes |
| Warm standby | Scaled-down full stack | Medium | Minutes |
| Active-active | Full production | Highest | Near zero |

### Distributed systems
- During a network partition you trade consistency against availability (CAP).
- Make operations **idempotent** so retries are safe.
- Keep application servers **stateless**; put state in databases and caches.

---

## 3. Networking

### Addressing
A /16 has 65,536 addresses, a /24 has 256 and a /28 has 16. Private ranges are 10.0.0.0/8, 172.16.0.0/12 and 192.168.0.0/16. Plan non-overlapping ranges before connecting networks.

### Standard three-tier layout
```mermaid
flowchart TD
  U[Users] --> CDN[CDN and WAF]
  CDN --> LB[Load balancer, public subnets]
  LB --> APP[App tier, private subnets, 2+ zones]
  APP --> CACHE[Cache]
  APP --> DB[(Database, primary and standby)]
  APP --> NAT[NAT gateway for outbound]
```

### Service mapping
| Purpose | AWS | Azure | GCP |
|---|---|---|---|
| Private network | VPC (regional) | VNet (regional) | VPC (global) |
| Instance firewall | Security groups | NSGs | Firewall rules and policies |
| Outbound NAT | NAT Gateway | NAT Gateway | Cloud NAT |
| L7 load balancer | ALB | Application Gateway | Application Load Balancer |
| Global entry | CloudFront, Global Accelerator | Front Door | Global load balancer, Cloud CDN |
| DNS | Route 53 | Azure DNS, Traffic Manager | Cloud DNS |
| Dedicated link | Direct Connect | ExpressRoute | Cloud Interconnect |
| Network hub | Transit Gateway | Virtual WAN | Network Connectivity Center |
| Private service access | PrivateLink | Private Link | Private Service Connect |

**Remember:** peering is not transitive. Stateful firewalls allow return traffic automatically; stateless ones (AWS NACLs) need rules both ways.

---

## 4. Identity and security

Every request answers: **who** (principal), **what** (action), **on which** (resource), **under what conditions**.

| Concept | AWS | Azure | GCP |
|---|---|---|---|
| Directory and SSO | IAM Identity Center | Entra ID | Cloud Identity |
| Permissions | IAM policies | RBAC role assignments | IAM allow policies |
| Workload identity | IAM role | Managed identity | Service account |
| Org guardrails | SCPs | Azure Policy | Organization policies |
| Keys | KMS | Key Vault | Cloud KMS |
| Secrets | Secrets Manager | Key Vault | Secret Manager |
| Threat detection | GuardDuty | Defender for Cloud, Sentinel | Security Command Center |
| Audit | CloudTrail | Activity log | Cloud Audit Logs |

### Security checklist
1. Enforce MFA and single sign-on; avoid long-lived keys.
2. Use workload identities and federation for applications and pipelines.
3. Grant least privilege and review it regularly.
4. Keep data private by default and block public storage access.
5. Encrypt at rest and in transit.
6. Centralize logs and alert on risky changes.
7. Patch and scan images and dependencies.

---

## 5. Compute

| Model | AWS | Azure | GCP | Choose when |
|---|---|---|---|---|
| Virtual machines | EC2 | Virtual Machines | Compute Engine | You need OS control |
| VM autoscaling | Auto Scaling group | Scale Set | Managed instance group | Fleet of identical VMs |
| Kubernetes | EKS | AKS | GKE | You need the Kubernetes ecosystem |
| Serverless containers | ECS on Fargate | Container Apps | Cloud Run | Containers without nodes |
| Functions | Lambda | Azure Functions | Cloud Run functions | Short, event-driven work |
| Web platform | Elastic Beanstalk | App Service | App Engine | Deploy code quickly |

**Purchasing:** on-demand for uncertain load, commitments for the steady baseline, Spot for interruptible work.

**Scaling:** scale on a metric that reflects demand (requests per instance, queue depth), set sensible minimums and maximums, and use health checks.

---

## 6. Storage

| Type | AWS | Azure | GCP | Use |
|---|---|---|---|---|
| Object | S3 | Blob Storage | Cloud Storage | Files, backups, data lakes |
| Block | EBS | Managed Disks | Persistent Disk, Hyperdisk | VM disks, databases |
| File | EFS, FSx | Azure Files | Filestore | Shared filesystems |
| Archive | S3 Glacier classes | Archive tier | Archive class | Long retention |

Protect data with versioning, lifecycle rules, immutability, cross-region replication and tested restores. Replication is not backup: deletions and corruption can replicate too.

---

## 7. Databases and analytics

| Need | AWS | Azure | GCP |
|---|---|---|---|
| Managed relational | RDS, Aurora | Azure SQL, Azure Database for PostgreSQL | Cloud SQL, AlloyDB |
| Global relational | Aurora DSQL, Aurora Global Database | Azure SQL geo-replication | Spanner |
| Document or key-value | DynamoDB | Cosmos DB | Firestore, Bigtable |
| Cache | ElastiCache | Azure Managed Redis | Memorystore |
| Warehouse | Redshift | Fabric, Synapse | BigQuery |
| Pipelines | Glue | Data Factory | Dataflow |

### Key ideas
- **Relational:** joins and transactions. **NoSQL:** design around access patterns for scale.
- **Read replicas** scale reads; **standbys** provide failover; **sharding** scales writes.
- A good **partition key** has many values and spreads load evenly.
- **OLTP** handles many small transactions; **OLAP** scans large data for analysis.
- **Caching:** cache-aside reads from cache, falls back to the database and stores the result. Plan expiry and invalidation.

---

## 8. Messaging and integration

| Pattern | AWS | Azure | GCP |
|---|---|---|---|
| Queue | SQS | Service Bus, Queue Storage | Pub/Sub, Cloud Tasks |
| Publish-subscribe | SNS | Service Bus topics | Pub/Sub |
| Event routing | EventBridge | Event Grid | Eventarc |
| Streaming | Kinesis, MSK | Event Hubs | Pub/Sub, Managed Kafka |
| Workflow | Step Functions | Logic Apps, Durable Functions | Workflows |
| API management | API Gateway | API Management | Apigee, API Gateway |

Queues decouple and absorb spikes. Assume messages can arrive twice, use dead-letter queues, and watch queue age.

---

## 9. AWS essentials

- **Organization:** Organizations → organizational units → accounts. Use separate accounts for environments.
- **Core services:** EC2, S3, VPC, IAM, RDS, Lambda, CloudWatch.
- **IAM logic:** default deny; explicit deny beats allow; guardrails limit but do not grant.
- **S3:** strong consistency, private by default, lifecycle rules for cost.
- **Resilience:** Multi-AZ for availability, read replicas for read scale, Route 53 for failover.
- **Well-Architected pillars:** operational excellence, security, reliability, performance efficiency, cost optimization, sustainability.

```bash
aws sts get-caller-identity
aws s3 ls
aws ec2 describe-instances --query 'Reservations[].Instances[].InstanceId'
aws logs tail /aws/lambda/my-function --follow
```

---

## 10. Azure essentials

- **Hierarchy:** management groups → subscriptions → resource groups → resources.
- **Core services:** VMs, Storage accounts, VNet, Entra ID, Azure SQL, Functions, Monitor.
- **Access:** RBAC roles assigned at a scope are inherited downward. Policy governs resource settings.
- **Redundancy:** LRS (one datacenter), ZRS (zones), GRS and GZRS (second region).
- **Load balancing:** Load Balancer (L4), Application Gateway (regional L7), Front Door (global HTTP), Traffic Manager (DNS).
- **Well-Architected pillars:** reliability, security, cost optimization, operational excellence, performance efficiency.

```bash
az login
az account show
az group create --name study-rg --location centralindia
az resource list --resource-group study-rg --output table
```

---

## 11. Google Cloud essentials

- **Hierarchy:** organization → folders → projects → resources.
- **Core services:** Compute Engine, Cloud Storage, VPC, IAM, Cloud SQL, Cloud Run, BigQuery.
- **Differentiators:** global VPC, live migration, BigQuery, Spanner, GKE Autopilot.
- **Identity:** prefer attached service accounts and federation over downloaded keys.
- **BigQuery cost:** select only needed columns, filter on partitions and set query byte limits.

```bash
gcloud auth login
gcloud config set project PROJECT_ID
gcloud compute instances list
gcloud storage ls
```

---

## 12. Containers and Kubernetes

An **image** is the packaged application; a **container** is a running instance of it.

```mermaid
flowchart LR
  I[Ingress] --> S[Service] --> P1[Pod]
  S --> P2[Pod]
  D[Deployment] -.manages.-> P1
  D -.manages.-> P2
```

- **Control plane:** API server, etcd, scheduler, controllers. **Nodes:** kubelet, runtime, Pods.
- **Configuration:** ConfigMaps for settings, Secrets for sensitive values.
- **Health:** readiness gates traffic; liveness restarts; startup covers slow boot.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: {name: web}
spec:
  replicas: 3
  selector: {matchLabels: {app: web}}
  template:
    metadata: {labels: {app: web}}
    spec:
      containers:
        - name: web
          image: nginx:1.27
          resources:
            requests: {cpu: 100m, memory: 128Mi}
            limits: {memory: 256Mi}
          readinessProbe:
            httpGet: {path: /, port: 80}
```

```bash
kubectl get pods
kubectl describe pod POD
kubectl logs POD --previous
kubectl rollout undo deployment/web
```

---

## 13. Infrastructure as code and CI/CD

Terraform workflow: `init` → `plan` → review → `apply`.

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

resource "aws_s3_bucket" "logs" {
  bucket_prefix = "study-logs-"
}
```

- Keep state remote, locked, encrypted and out of Git.
- Native tools: CloudFormation and CDK (AWS), Bicep (Azure), Infrastructure Manager (GCP, Terraform-based).

**Pipeline:** commit → build → test → scan → store artifact → deploy to staging → approve → progressive production rollout → monitor. Build once and promote the same artifact.

---

## 14. Reliability and observability

- **Signals:** metrics show that something is wrong, traces show where, logs help show why.
- **Golden signals:** latency, traffic, errors, saturation.
- **SLOs:** alert on user impact and error budget burn, not every CPU spike.
- **Resilience patterns:** timeouts, retries with backoff and jitter, circuit breakers, bulkheads, load shedding, graceful degradation.
- **Incidents:** detect → declare → mitigate → communicate → resolve → blameless review.

| | AWS | Azure | GCP |
|---|---|---|---|
| Metrics and logs | CloudWatch | Azure Monitor, Log Analytics | Cloud Monitoring, Logging |
| Tracing | X-Ray | Application Insights | Cloud Trace |

---

## 15. Cost management

1. **See:** tag resources, assign owners, set budgets and anomaly alerts.
2. **Remove:** idle VMs, unattached disks, old snapshots, unused IPs.
3. **Rightsize:** use utilization data; schedule non-production shutdowns.
4. **Re-architect:** autoscaling, storage tiers, caching, less data transfer.
5. **Commit:** buy discounts only for a proven steady baseline.

Watch for hidden costs: data egress, cross-zone traffic, NAT processing and log ingestion.

---

## 16. Migration

Phases: **assess** (inventory and dependencies) → **plan** (waves, landing zone) → **migrate** → **optimize**.

| Strategy | Meaning |
|---|---|
| Rehost | Move as is |
| Replatform | Small improvements, such as a managed database |
| Refactor | Redesign for cloud |
| Repurchase | Switch to SaaS |
| Relocate | Move the platform without changing workloads |
| Retain / Retire | Keep where it is / switch off |

Tools: AWS Database Migration Service, Azure Migrate, GCP Migration Center and Database Migration Service.

---

## 17. AI services

| Need | AWS | Azure | GCP |
|---|---|---|---|
| Foundation models and agents | Bedrock | Microsoft Foundry | Gemini Enterprise Agent Platform |
| Custom ML | SageMaker AI | Azure Machine Learning | Gemini Enterprise Agent Platform |

**RAG:** split documents into chunks → create embeddings → store in a vector index → retrieve relevant chunks for a question → give them to the model → return an answer with sources. Enforce user permissions at retrieval, treat retrieved text as untrusted and measure answer quality.

---

## 18. Architecture case studies

Use this method: **requirements → estimates → design → data → failure modes → security → cost.**

### A. E-commerce site
- **Ask:** traffic peaks, regions, RTO and RPO, payment compliance.
- **Design:** CDN and WAF, autoscaled stateless services, cache for catalog, relational database for orders, queue for fulfilment.
- **Failure handling:** idempotent order creation, retries, dead-letter queue, multi-zone database.
- **Trade-off:** multi-region improves recovery but complicates order consistency.

### B. File-processing system
- **Design:** upload through signed URL → object storage → event → queue → workers or functions → result store → notification.
- **Why a queue:** absorbs bursts and retries failures.

### C. Real-time analytics
- **Design:** producers → stream → processor (windowing, late data, deduplication) → warehouse → dashboard. Keep raw events so you can replay.

---

## 19. Troubleshooting

Method: define the symptom and scope → check what changed → read metrics and logs → test layer by layer → mitigate → find the root cause.

| Symptom | Check first |
|---|---|
| Connection timeout | Routes, firewall rules, listening port |
| Access denied | Identity in use, policies, explicit denies, guardrails |
| HTTP 502 / 503 / 504 | Bad backend response / no capacity or unavailable / backend too slow |
| Slow application | Traces, database queries, saturation, dependencies |
| Cost spike | Billing by service, region and resource; compromise |

---

## 20. Hands-on labs

Use a free tier or trial, set a budget alert first, and delete resources afterwards. Some of these services can incur charges.

1. **Web server:** create a network and a VM, serve a page, then lock down the firewall.
2. **High availability:** put two or more VMs behind a load balancer and stop one.
3. **Serverless:** upload a file to storage and process it with a function.
4. **Containers:** build an image and run it on Cloud Run, Container Apps or ECS.
5. **IaC and CI/CD:** recreate lab 1 with Terraform and deploy it from a pipeline without stored keys.
6. **Observability:** add a dashboard and an alert, then trigger a failure.

---

## 21. Interview technique and revision sheet

**Answer structure:** define it → say when to use it → give a trade-off → add your example.

For design questions, ask about requirements before drawing. For experience questions, use situation, task, action, result. If you do not know something, say so and explain how you would find out.

### Night-before revision
- IaaS, PaaS, SaaS and shared responsibility
- High availability vs disaster recovery; RPO vs RTO
- Public vs private subnet; L4 vs L7
- Stateful vs stateless firewall
- Roles, managed identities and service accounts
- Object vs block vs file storage
- SQL vs NoSQL; replica vs standby
- Queue vs publish-subscribe vs stream
- Container vs VM; readiness vs liveness
- Blue-green vs canary vs rolling

### Further study
AWS Skill Builder, Microsoft Learn and Google Skills offer official training. Certifications that match this level include AWS Solutions Architect Associate, Azure Administrator (AZ-104) and Google Associate Cloud Engineer. Check each provider's current exam guide.
