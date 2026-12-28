# Cloud Guide: Theory

Companion file: `04_cloud_practical.md`. Examples lean on AWS, with Azure and Google Cloud equivalents.

## 1. What is cloud computing?

On-demand computing resources delivered over a network and billed by use.

**Five NIST characteristics:** on-demand self-service, broad network access, resource pooling, rapid elasticity, measured service.

**Benefits:** speed, elasticity, global reach, pay per use. **Risks:** surprise bills, misconfiguration, vendor lock-in, compliance constraints.

**CapEx vs OpEx:** buying hardware up front versus paying as you consume.

## 2. Service and deployment models

| Model | You manage | Example |
|---|---|---|
| IaaS | OS, runtime, app, data | EC2, Azure VM, Compute Engine |
| PaaS | App and data | Elastic Beanstalk, App Service, App Engine |
| FaaS | Function code and data | Lambda, Azure Functions, Cloud Run functions |
| SaaS | Your data and users | Gmail, Microsoft 365 |

**Deployment models:** public, private, hybrid, community. **Multi-cloud** means using more than one provider.

**Shared responsibility:** the provider secures the underlying infrastructure. You secure your data, identities and configuration. How much else you own depends on the service model.

## 3. Global infrastructure
- **Region:** a geographic area with multiple isolated zones.
- **Availability Zone:** one or more data centres with independent power and networking.
- **Edge location:** a point near users for CDN and DNS.

Pick a region by latency, data residency law, service availability and price.

## 4. Core services

| Need | AWS | Azure | Google Cloud |
|---|---|---|---|
| Virtual machine | EC2 | Virtual Machines | Compute Engine |
| Object storage | S3 | Blob Storage | Cloud Storage |
| Block storage | EBS | Managed Disks | Persistent Disk |
| File storage | EFS | Azure Files | Filestore |
| Relational DB | RDS / Aurora | Azure SQL | Cloud SQL |
| NoSQL | DynamoDB | Cosmos DB | Firestore / Bigtable |
| Warehouse | Redshift | Fabric | BigQuery |
| Network | VPC | VNet | VPC |
| Identity | IAM | Entra ID + RBAC | Cloud IAM |
| Kubernetes | EKS | AKS | GKE |
| Queue | SQS | Service Bus | Pub/Sub |
| Monitoring | CloudWatch | Azure Monitor | Cloud Monitoring |

## 5. Compute
- **VMs:** full OS control.
- **Containers:** package the app with its dependencies and share the host kernel.
- **Serverless:** no servers to manage, scales automatically, can have cold starts and execution limits.

**Purchase options:** on-demand, reserved or savings plans (commitment discount), spot (cheap but can be interrupted).

**Scaling:** vertical means a bigger machine. Horizontal means more machines. Autoscaling adjusts capacity from metrics. Stateless services scale horizontally most easily.

## 6. Storage
- **Object:** files with metadata, accessed by API. Good for backups, media, data lakes.
- **Block:** disks for VMs and databases.
- **File:** shared filesystem.

Use storage classes and lifecycle rules to move old data to cheaper tiers. **Durability** is the chance data is not lost. **Availability** is the chance you can reach it now.

## 7. Networking

- **VPC:** your isolated virtual network.
- **CIDR:** `10.0.0.0/16` has 65,536 addresses; a `/24` has 256. AWS reserves 5 in each subnet.
- **Public subnet:** has a route to an internet gateway.
- **Private subnet:** no direct inbound internet route. Outbound access typically uses a NAT gateway.
- **Security group:** stateful, instance level, allow rules only.
- **Network ACL:** stateless, subnet level, allow and deny rules.
- **Load balancer:** layer 7 (HTTP routing) or layer 4 (TCP/UDP).
- **DNS** maps names to addresses. A **CDN** caches content close to users.

## 8. Identity and security
- **Authentication** proves who you are; **authorization** decides what you may do.
- Prefer **roles** with temporary credentials over long-lived access keys.
- Apply least privilege and MFA, and never commit secrets to Git.
- Encrypt at rest (KMS keys) and in transit (TLS).
- **Zero trust:** verify every request, whatever network it comes from.

## 9. Reliability and disaster recovery

**High availability** keeps a service running through component failure. **Disaster recovery** restores it after a major event. **RPO** is tolerable data loss; **RTO** is tolerable downtime.

| DR strategy | Cost | Recovery |
|---|---|---|
| Backup and restore | Lowest | Slowest |
| Pilot light | Low | Faster |
| Warm standby | Medium | Fast |
| Active-active | Highest | Near immediate |

## 10. Architecture patterns
- **Monolith:** one deployable unit, simple to start.
- **Microservices:** independently deployed services, with more operational overhead.
- **Event-driven:** services communicate through events and queues.
- **Queue vs pub/sub:** a queue gives each message to one consumer group; pub/sub gives a copy to every subscriber.
- **Idempotency:** repeating a request has the same effect as doing it once.
- **Retries** need exponential backoff and jitter. A **circuit breaker** stops calls to a failing dependency.

**AWS Well-Architected pillars:** operational excellence, security, reliability, performance efficiency, cost optimization, sustainability.

## 11. DevOps
- **Docker:** an image is the template; a container is a running instance.
- **Kubernetes:** a Pod runs containers, a Deployment manages replicas, a Service gives a stable address, Ingress or Gateway routes external traffic.
- **IaC:** infrastructure defined in code (Terraform, CloudFormation, Bicep). It is repeatable and reviewable.
- **CI** builds and tests every change. **CD** delivers or deploys it.
- **Release styles:** rolling, blue-green, canary.
- **Observability:** metrics, logs and traces.
- **SLI** is a measurement, **SLO** the target, **SLA** the contract.

## 12. Cost management
Set budgets and alerts, tag resources, right-size, stop idle systems, apply lifecycle rules and watch data transfer and NAT gateway charges.

## 13. Interview questions

### Basic

**1. IaaS vs PaaS vs SaaS?**
They differ in how much you manage: most with IaaS, only data and users with SaaS.

**2. Region vs Availability Zone?**
A region is a geographic area. Zones are isolated locations inside it.

**3. Scalability vs elasticity?**
Scalability is the ability to handle more load. Elasticity is adjusting capacity automatically as load changes.

**4. Object vs block storage?**
Object storage is API-accessed whole objects. Block storage acts as a disk with low-latency reads and writes.

### Intermediate

**5. Security group vs NACL?**
Security groups are stateful and attach to resources. NACLs are stateless and attach to subnets.

**6. How does a private instance reach the internet?**
Through a NAT gateway in a public subnet, with a route from the private subnet.

**7. Why use IAM roles instead of access keys?**
Roles give short-lived, automatically rotated credentials.

**8. Container vs VM?**
A VM has its own guest OS. A container shares the host kernel, so it is lighter and starts faster, with weaker isolation.

**9. What is a cold start?**
The delay while a serverless platform prepares a new execution environment.

### Scenario

**10. Design a highly available web app.**
CDN and DNS, a load balancer across at least two zones, autoscaled stateless instances, a Multi-AZ database, a cache, object storage for files, monitoring and tested backups.

**11. The bill doubled. What do you check?**
Cost breakdown by service, region and tag; new or idle resources; data transfer; logging volume; signs of compromised credentials.

**12. An app cannot reach its database. How do you debug?**
DNS, route tables, security groups, NACLs, database listening state, credentials, TLS settings and connection limits.

**13. How do you handle a traffic spike?**
Autoscaling, caching, queues to buffer writes, rate limiting and load testing beforehand.

**14. How do you manage Terraform state in a team?**
Use an encrypted remote backend with locking and restricted access. State can contain secrets.

**15. How do you deploy with zero downtime?**
Rolling, blue-green or canary releases with health checks, backward-compatible schema changes and a rollback plan.
