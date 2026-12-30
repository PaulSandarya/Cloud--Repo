# Cloud Interview Questions and Answers: AWS, Azure and GCP

**Total questions: 310**

- Cloud Fundamentals
- Amazon Web Services (AWS)
- Microsoft Azure
- Google Cloud Platform (GCP)
- Cross-Cloud, DevOps and Operations
- Scenario-Based Questions

## Cloud Fundamentals


### Core Concepts

**1. What is cloud computing, and what are its essential characteristics?**

On-demand delivery of computing resources over a network with pay-per-use pricing. NIST's five characteristics: on-demand self-service, broad network access, resource pooling, rapid elasticity and measured service.

**2. Explain IaaS, PaaS and SaaS with an example of each.**

IaaS gives raw infrastructure (EC2); PaaS gives a managed platform for your code (App Service); SaaS is finished software (Microsoft 365). You manage less as you move from IaaS to SaaS.

**3. Compare public, private, hybrid and multi-cloud models.**

Public is shared provider infrastructure; private is dedicated to one organization; hybrid connects on-premises or private with public; multi-cloud uses more than one provider.

**4. What is the shared responsibility model?**

The provider secures the cloud itself (facilities, hardware, virtualization); the customer secures what they put in it (data, identities, configuration). The split shifts with the service model.

**5. How do CapEx and OpEx differ in cloud adoption?**

CapEx is up-front spending on owned assets that depreciate; OpEx is ongoing consumption spending. Cloud moves much IT cost to OpEx, so usage needs active control.

**6. What is the difference between scalability and elasticity?**

Scalability is the ability to handle more load by adding resources. Elasticity is adding and removing them automatically as demand changes.

**7. Compare vertical and horizontal scaling.**

Vertical scaling makes one machine bigger (limited, often needs a restart). Horizontal scaling adds machines (needs load balancing and preferably stateless design).

**8. What is the difference between high availability, fault tolerance and disaster recovery?**

High availability minimizes downtime; fault tolerance continues with no interruption despite a failure; disaster recovery restores service after a major event.

**9. Define RPO and RTO and explain how they shape a DR design.**

RPO is how much data loss is acceptable, measured in time; RTO is how long restoration may take. Tighter targets require more replication and standby capacity, so cost rises.

**10. What are regions, availability zones and edge locations?**

A region is a geographic area; an availability zone is one or more isolated data centers within it; edge locations serve cached content and network entry close to users.

**11. What is serverless computing, and what are its limits?**

The provider runs and scales the servers and you pay mainly for use. Limits include cold starts, execution time caps, statelessness and some lock-in.

**12. Compare virtual machines and containers.**

VMs virtualize hardware and each runs its own OS. Containers share the host kernel, so they are lighter and start faster but isolate less strongly.

**13. What is a hypervisor, and what types exist?**

Software that creates and runs VMs. Type 1 runs directly on hardware (KVM, Hyper-V, ESXi); Type 2 runs on a host OS (VirtualBox).

**14. What is multi-tenancy, and how is isolation achieved?**

Many customers share infrastructure, separated logically through virtualization, network segmentation, identity controls and encryption.

**15. Compare object, block and file storage.**

Object storage holds data plus metadata accessed by API; block storage presents raw disks to a server; file storage provides a shared filesystem over NFS or SMB.

**16. What is eventual consistency, and how does it differ from strong consistency?**

Eventual consistency lets replicas differ briefly before converging. Strong consistency guarantees a read reflects the latest committed write.

**17. Explain the CAP theorem with a cloud example.**

During a network partition a distributed system must choose consistency or availability. A quorum database may reject writes to stay consistent; an eventually consistent one keeps accepting them.

**18. What is a CDN, and when would you use one?**

A distributed cache at edge locations. Use it to cut latency and origin load for static and cacheable content.

**19. What is the difference between stateless and stateful applications?**

Stateless instances keep no session data between requests, so any instance can serve them. Stateful ones retain data, which complicates scaling and failover.

**20. What are SLAs, SLOs and SLIs?**

An SLI is a measured indicator, an SLO is the internal target for it, and an SLA is the contractual promise with consequences if missed.


### Networking and Security Basics

**21. What is a virtual private network in the cloud?**

A logically isolated network in the provider's cloud where you control address ranges, subnets, routing and filtering.

**22. Explain CIDR notation. How many addresses does a /24 contain?**

CIDR writes an address block as a prefix length. A /24 has 256 addresses; AWS and Azure reserve 5 per subnet (251 usable) and Google Cloud reserves 4 (252).

**23. What is the difference between a public and a private subnet?**

A public subnet has a route allowing direct internet traffic to and from resources with public IPs. A private subnet has no direct inbound path.

**24. Compare Layer 4 and Layer 7 load balancing.**

Layer 4 routes by IP and port and is fast and protocol-agnostic. Layer 7 understands HTTP, so it can route by host, path or header and terminate TLS.

**25. How does DNS resolution work?**

A client asks a recursive resolver, which checks its cache, then queries root, TLD and authoritative servers and returns the record with a TTL.

**26. What is the principle of least privilege?**

Grant only the permissions needed for the task, for only as long as needed.

**27. Compare authentication and authorization.**

Authentication verifies who you are; authorization decides what you may do.

**28. What is the difference between encryption at rest and in transit?**

At rest protects stored data on disks and backups; in transit protects data moving over networks, typically with TLS.

**29. What is zero trust architecture?**

Never trust based on network location; verify every request using identity, device and context, apply least privilege and assume breach.

**30. How does envelope encryption work?**

Data is encrypted with a data key, and that data key is encrypted by a master key held in a KMS. Only the wrapped data key is stored with the data.


## Amazon Web Services (AWS)


### Compute

**31. What is Amazon EC2, and what are its instance families?**

AWS's virtual machine service. Families include general purpose (M, T), compute (C), memory (R, X), storage (I, D) and accelerated (P, G, Inf, Trn).

**32. Compare On-Demand, Reserved, Spot and Savings Plans pricing.**

On-Demand has no commitment; Reserved Instances and Savings Plans discount for 1 or 3 year commitments; Spot is cheapest but can be reclaimed with a two-minute notice.

**33. What is an AMI, and how do you create a golden image?**

An Amazon Machine Image is a launch template for the root volume and settings. Build a golden image by hardening and configuring an instance, ideally automated with EC2 Image Builder or Packer.

**34. Compare EBS-backed and instance store volumes.**

EBS volumes persist independently and allow stop and start. Instance store is very fast local disk whose data is lost on stop, termination or hardware failure.

**35. How does EC2 Auto Scaling work?**

An Auto Scaling group keeps between a minimum and maximum number of instances across zones, replaces unhealthy ones and scales using policies.

**36. Compare target tracking, step and scheduled scaling policies.**

Target tracking holds a metric at a set value; step scaling adds capacity by size of alarm breach; scheduled scaling changes capacity at known times.

**37. What are placement groups, and what types exist?**

Cluster packs instances close for low latency; spread puts them on distinct hardware; partition separates groups onto different racks.

**38. What is EC2 user data, and how does it differ from instance metadata?**

User data is a script or config you supply, run at first boot by default. Metadata is information about the instance, queried from a local endpoint.

**39. Why should IMDSv2 be preferred over IMDSv1?**

IMDSv2 requires a session token obtained with a PUT request, which blocks many SSRF attacks that could steal role credentials under IMDSv1.

**40. What is AWS Lambda, and what triggers can invoke it?**

Serverless functions run in response to events such as API Gateway requests, S3 uploads, SQS messages, DynamoDB Streams and EventBridge schedules.

**41. What causes Lambda cold starts, and how can you reduce them?**

A cold start happens when a new execution environment initializes. Reduce it with smaller packages, lighter initialization, SnapStart or provisioned concurrency.

**42. Compare reserved and provisioned concurrency in Lambda.**

Reserved concurrency guarantees and caps a function's share. Provisioned concurrency keeps environments pre-initialized, at extra cost.

**43. When would you choose ECS, EKS or Fargate?**

ECS is AWS's simpler orchestrator; EKS is managed Kubernetes; Fargate is serverless compute that either can use so you manage no nodes.

**44. What is the difference between an ECS task role and a task execution role?**

The task role gives application code its AWS permissions. The execution role lets the ECS agent pull images, write logs and fetch secrets.

**45. When would you use Elastic Beanstalk?**

When you want to upload code and have AWS provision load balancing, scaling and monitoring while keeping access to the underlying resources.

**46. What is AWS Batch used for?**

Running queued batch jobs, provisioning suitable compute automatically.


### Storage

**47. What are the main S3 storage classes?**

Standard, Intelligent-Tiering, Standard-IA, One Zone-IA, Express One Zone, Glacier Instant Retrieval, Glacier Flexible Retrieval and Glacier Deep Archive.

**48. What consistency model does S3 provide?**

Strong read-after-write consistency for PUTs, overwrites, deletes and listings.

**49. How do S3 lifecycle policies work?**

Rules that transition objects to cheaper classes or expire them by age, prefix or tag, including old versions and incomplete uploads.

**50. How do S3 versioning and Object Lock protect data?**

Versioning keeps previous versions for recovery. Object Lock enforces write-once-read-many retention in governance or compliance mode.

**51. Compare bucket policies, IAM policies and ACLs.**

IAM policies attach to identities; bucket policies attach to the bucket and suit cross-account access; ACLs are legacy and disabled by default on new buckets.

**52. How would you securely share a private S3 object temporarily?**

Generate a presigned URL with a short expiry.

**53. What is S3 multipart upload, and when should you use it?**

Uploading an object in parallel parts with per-part retries. Recommended above about 100 MB and required above 5 GB.

**54. How can you improve S3 performance for heavy workloads?**

Parallelize requests, spread load across prefixes, use multipart and byte-range fetches, add CloudFront, or use Express One Zone for very low latency.

**55. Compare EBS, EFS and FSx.**

EBS is block storage for instances in one zone; EFS is elastic shared NFS; FSx offers managed Windows File Server, Lustre, NetApp ONTAP and OpenZFS.

**56. Compare the gp3, io2, st1 and sc1 EBS volume types.**

gp3 is general SSD with separately provisioned IOPS; io2 is high-performance, high-durability SSD; st1 is throughput HDD; sc1 is the cheapest cold HDD.

**57. How do EBS snapshots work?**

Incremental point-in-time copies stored by AWS in S3-backed storage. They can be copied across regions and used to create new volumes.

**58. What is AWS Storage Gateway?**

A hybrid service giving on-premises applications file, volume or tape interfaces backed by AWS storage.


### Networking

**59. What are the core components of a VPC?**

CIDR block, subnets, route tables, gateways, security groups, network ACLs and endpoints.

**60. Compare security groups and network ACLs.**

Security groups are stateful, attach to network interfaces and only allow. NACLs are stateless, apply to subnets and have ordered allow and deny rules.

**61. Compare an Internet Gateway and a NAT Gateway.**

An Internet Gateway enables two-way internet traffic for public IPs. A NAT Gateway lets private resources connect outbound without accepting unsolicited inbound.

**62. Compare gateway endpoints and interface endpoints.**

Gateway endpoints are free route table targets for S3 and DynamoDB. Interface endpoints are private IPs powered by PrivateLink for many services.

**63. What is AWS PrivateLink?**

Private access to a specific service through an endpoint, without exposing traffic to the internet or connecting whole networks.

**64. Compare VPC peering and Transit Gateway.**

Peering is a one-to-one, non-transitive link. Transit Gateway is a regional hub connecting many VPCs and on-premises networks.

**65. Compare Direct Connect and Site-to-Site VPN.**

Direct Connect is a dedicated physical link with consistent performance; VPN is encrypted over the internet and quicker to set up.

**66. Compare ALB, NLB and Gateway Load Balancer.**

ALB is Layer 7 HTTP; NLB is Layer 4 with very high performance and static IPs; GWLB inserts third-party network appliances transparently.

**67. What routing policies does Route 53 offer?**

Simple, weighted, latency, failover, geolocation, geoproximity, IP-based and multivalue answer.

**68. What is the difference between a Route 53 alias record and a CNAME?**

Alias records are a Route 53 feature that can point the zone apex at AWS resources. A CNAME cannot sit at the apex.

**69. How do CloudFront and Global Accelerator differ?**

CloudFront caches content at the edge. Global Accelerator gives static anycast IPs and routes TCP or UDP over the AWS backbone, without caching.

**70. What are VPC Flow Logs?**

Records of IP traffic metadata (addresses, ports, accept or reject) for troubleshooting and security analysis, not packet contents.


### Identity and Security

**71. Compare IAM users, groups, roles and policies.**

Users are long-term identities; groups collect users; roles are assumed for temporary credentials; policies are JSON permission documents.

**72. How is an IAM policy evaluated when allow and deny conflict?**

Everything is denied by default, an explicit allow is needed, and any explicit deny wins. SCPs, boundaries and session policies further limit the result.

**73. How does cross-account access work with STS?**

The target account's role trusts the source principal; the caller uses sts:AssumeRole and receives temporary credentials. Use an external ID for third parties.

**74. What are service control policies in AWS Organizations?**

Organization-wide guardrails that cap the maximum permissions in member accounts. They grant nothing themselves.

**75. What are permission boundaries?**

A managed policy that sets the maximum permissions an IAM user or role can receive.

**76. Compare AWS KMS and CloudHSM.**

KMS is a managed, multi-tenant key service integrated with AWS services. CloudHSM gives dedicated hardware modules under your control.

**77. Compare Secrets Manager and Systems Manager Parameter Store.**

Secrets Manager offers built-in rotation for secrets at a per-secret cost. Parameter Store holds configuration and SecureString values, with a free standard tier.

**78. Compare AWS WAF, Shield and Network Firewall.**

WAF filters web requests; Shield protects against DDoS; Network Firewall inspects and filters VPC traffic.

**79. What do GuardDuty, Inspector and Macie each do?**

GuardDuty detects threats from logs and activity; Inspector scans workloads for vulnerabilities; Macie discovers sensitive data in S3.

**80. What is IAM Identity Center?**

Central workforce single sign-on to multiple AWS accounts and applications, with permission sets and external identity provider support.


### Databases

**81. Compare RDS and Aurora.**

RDS manages standard engines. Aurora is AWS's MySQL and PostgreSQL compatible engine with distributed storage and faster failover.

**82. What is the difference between RDS Multi-AZ and read replicas?**

Multi-AZ is for availability with synchronous standby and automatic failover. Read replicas are asynchronous and scale reads.

**83. How does Aurora store and replicate data?**

It keeps six copies across three zones in a shared storage layer, using a 4-of-6 write quorum and 3-of-6 read quorum.

**84. How do you choose a DynamoDB partition key?**

Pick a high-cardinality attribute that spreads traffic evenly and matches your access patterns.

**85. Compare local and global secondary indexes.**

A local index shares the partition key with another sort key and is created with the table. A global index has any keys, can be added later and reads are eventually consistent.

**86. Compare DynamoDB on-demand and provisioned capacity.**

On-demand charges per request and suits spiky traffic. Provisioned sets read and write capacity, optionally auto scaled, and suits steady load.

**87. What are DynamoDB Streams?**

An ordered log of item changes kept for 24 hours, used to trigger functions or replicate data.

**88. When would you use ElastiCache, and with which engines?**

For caching, sessions and leaderboards to get very low latency. Engines are Valkey, Redis OSS and Memcached.

**89. What is Amazon Redshift, and how does it differ from RDS?**

A columnar, massively parallel data warehouse for analytics. RDS is mainly for transactional workloads.

**90. What does RDS Proxy solve?**

It pools and reuses database connections, which helps serverless apps and speeds failover.


### Integration, Monitoring and IaC

**91. Compare SQS, SNS and EventBridge.**

SQS is a pull-based queue; SNS is publish-subscribe fan-out; EventBridge is an event bus with content-based routing and SaaS integrations.

**92. Compare SQS standard and FIFO queues.**

Standard gives very high throughput, at-least-once delivery and best-effort order. FIFO preserves order within a message group and deduplicates.

**93. What are visibility timeouts and dead-letter queues?**

The timeout hides a received message while it is processed. Messages that repeatedly fail move to a dead-letter queue for inspection.

**94. Compare Kinesis Data Streams and SQS.**

Kinesis is an ordered, replayable stream with multiple consumers. SQS is a work queue where messages are deleted once processed.

**95. What are AWS Step Functions used for?**

Orchestrating multi-step workflows with state, branching, retries and error handling.

**96. How does API Gateway handle throttling and authorization?**

It applies rate and burst limits and usage plans, and authorizes with IAM, Cognito, JWT or Lambda authorizers, depending on API type.

**97. Compare CloudWatch, CloudTrail and AWS Config.**

CloudWatch covers metrics, logs and alarms; CloudTrail records API activity; Config tracks resource configuration and compliance.

**98. What is AWS X-Ray used for, and how does it relate to OpenTelemetry?**

Distributed tracing across services. AWS now recommends OpenTelemetry for instrumentation, with traces sent to X-Ray.

**99. Explain CloudFormation stacks, change sets and drift detection.**

A stack is a set of resources managed from a template; a change set previews updates; drift detection finds changes made outside the template.

**100. What is the AWS CDK?**

A framework for defining infrastructure in languages such as TypeScript or Python, which synthesizes CloudFormation templates.


### Architecture, Cost and AI

**101. What are the pillars of the AWS Well-Architected Framework?**

Operational excellence, security, reliability, performance efficiency, cost optimization and sustainability.

**102. Compare backup and restore, pilot light, warm standby and active-active DR.**

In rising order of cost and recovery speed: restore from backups; keep core data services running; run a scaled-down full copy; serve from multiple sites at once.

**103. How would you find and reduce unexpected AWS costs?**

Use Cost Explorer and the Cost and Usage Report, find the service and tag responsible, remove idle resources, rightsize, then commit to discounts. Add budgets and anomaly detection.

**104. What is Amazon Bedrock?**

A managed service for building generative AI applications with foundation models through APIs, with agents, knowledge bases and guardrails.

**105. How does Amazon SageMaker AI differ from Bedrock?**

SageMaker AI is for building, training and hosting your own ML models. Bedrock is for consuming and customizing foundation models with less infrastructure work.


## Microsoft Azure


### Fundamentals and Governance

**106. Explain management groups, subscriptions, resource groups and resources.**

Management groups organize subscriptions; subscriptions are billing and limit boundaries; resource groups are containers for resources. Policy and access inherit downward.

**107. What is Azure Resource Manager?**

The deployment and management layer through which all Azure create, update and delete requests pass.

**108. What are Azure region pairs?**

Predefined pairs of regions, used by some services for geo-replication and sequenced updates. Many newer regions have no pair and rely on zones.

**109. Compare availability sets and availability zones.**

Availability sets spread VMs across fault and update domains within a datacenter. Zones are separate locations with independent power, cooling and network.

**110. How does Azure Policy differ from Azure RBAC?**

Policy controls what resources may look like; RBAC controls who can perform actions.

**111. What are resource locks?**

CanNotDelete or ReadOnly settings that prevent accidental changes, regardless of the user's role.

**112. How are tags used for governance?**

Name-value metadata used for cost allocation, ownership and automation. Enforce them with Azure Policy.

**113. What is an Azure landing zone?**

A pre-configured, governed environment of management groups, networking, identity and policy ready for workloads.

**114. What does Azure Advisor do?**

Gives recommendations on reliability, security, performance, cost and operational excellence.


### Compute

**115. What VM series does Azure offer, and when would you use each?**

B burstable, D general purpose, F compute, E and M memory, L storage, N GPU and H high-performance computing.

**116. What are Virtual Machine Scale Sets?**

A group of VMs that can autoscale and spread across zones behind a load balancer.

**117. Compare Spot VMs, reservations and savings plans in Azure.**

Spot uses spare capacity and can be evicted; reservations commit to specific resource types; savings plans commit to hourly compute spend with more flexibility.

**118. Compare Azure App Service, Container Apps and AKS.**

App Service hosts web apps and APIs; Container Apps runs serverless containers with event scaling; AKS gives full Kubernetes control.

**119. What are App Service deployment slots?**

Separate live environments such as staging that can be warmed up and swapped into production, and swapped back to roll back.

**120. What are App Service plans?**

They define the region, size, count and pricing tier of the compute that apps run on. Apps in one plan share it.

**121. What hosting plans does Azure Functions offer?**

Flex Consumption (recommended serverless), Premium, Dedicated (App Service), Container Apps and the legacy Consumption plan.

**122. What are triggers and bindings in Azure Functions?**

A trigger starts a function; bindings connect inputs and outputs declaratively without client boilerplate.

**123. What are Durable Functions?**

An extension for stateful workflows in code, supporting chaining, fan-out and fan-in, and waiting for human input.

**124. When would you use Azure Container Instances?**

For short-lived or simple isolated containers without an orchestrator.

**125. How does AKS handle node pools and upgrades?**

Separate system and user node pools scale independently. Upgrades replace nodes by cordoning and draining, using surge capacity and respecting disruption budgets.

**126. What is Azure Virtual Desktop?**

A managed service delivering Windows desktops and apps remotely.


### Storage

**127. What services does an Azure Storage account provide?**

Blob containers, file shares, queues and tables; Data Lake Storage is enabled on blob through hierarchical namespace.

**128. Compare hot, cool, cold and archive access tiers.**

Hot for frequent access; cool and cold for infrequent; archive is offline and needs rehydration. Storage gets cheaper and access costlier as you go colder.

**129. Compare LRS, ZRS, GRS and GZRS redundancy.**

LRS keeps 3 copies in one datacenter; ZRS across zones; GRS adds asynchronous copy to a secondary region; GZRS combines zone and geo redundancy.

**130. Compare block, append and page blobs.**

Block blobs suit files and media; append blobs suit logs; page blobs support random reads and writes.

**131. What is a shared access signature, and what types exist?**

A signed token granting limited, time-bound access. Types are user delegation, service and account SAS; user delegation is preferred as it uses Entra credentials.

**132. Compare Azure Files and Blob Storage.**

Files provides SMB and NFS shares; Blob is API-based object storage.

**133. What are Azure managed disk types?**

Ultra Disk, Premium SSD v2, Premium SSD, Standard SSD and Standard HDD.

**134. How does blob lifecycle management work?**

Rules that move blobs between tiers or delete them based on age or access time.

**135. What is Azure Data Lake Storage Gen2?**

Blob Storage with a hierarchical namespace, directory-level ACLs and analytics-optimized access.


### Networking

**136. What is an Azure Virtual Network?**

A private, regional network in Azure with subnets, routing and connectivity to other networks.

**137. Compare network security groups and application security groups.**

NSGs hold allow and deny rules for subnets or NICs. ASGs group VMs logically so NSG rules can target them by role instead of IP.

**138. Compare Azure Load Balancer, Application Gateway, Front Door and Traffic Manager.**

Load Balancer is Layer 4; Application Gateway is regional Layer 7 with WAF; Front Door is global HTTP delivery and routing; Traffic Manager is DNS-based routing.

**139. Compare service endpoints and private endpoints.**

Service endpoints secure a service's public endpoint to your subnet. Private endpoints give the service a private IP in your VNet.

**140. How does VNet peering work, and is it transitive?**

It links VNets privately over the Microsoft backbone. It is not transitive; use a hub with a firewall or NVA, or Virtual WAN.

**141. Compare ExpressRoute and VPN Gateway.**

ExpressRoute is private connectivity through a provider and not over the internet; VPN Gateway builds encrypted tunnels over the internet.

**142. What is a hub-and-spoke topology?**

A central hub holds shared services and connectivity; workload spokes peer to it.

**143. What is Azure Firewall?**

A managed, stateful firewall for central filtering of network and application traffic.

**144. What is Azure Bastion?**

Managed RDP and SSH access to VMs without giving them public IPs.

**145. How do user-defined routes work?**

Custom routes that override system routes, for example to force traffic through a firewall.


### Identity and Security

**146. What is Microsoft Entra ID, and how does it differ from Active Directory Domain Services?**

Entra ID is cloud identity using protocols such as OAuth, OIDC and SAML. AD DS is a domain service using Kerberos, LDAP and Group Policy.

**147. Compare system-assigned and user-assigned managed identities.**

System-assigned is tied to one resource's lifecycle. User-assigned is standalone and can be shared.

**148. What is the difference between an app registration and a service principal?**

An app registration is the application's global definition; a service principal is its local identity in a tenant, which receives permissions.

**149. How does Conditional Access work?**

Policies evaluate signals such as user, device, location and risk, then allow, block or require controls such as MFA.

**150. What is Privileged Identity Management?**

Just-in-time, time-limited and approvable activation of privileged roles, with auditing.

**151. Compare Entra roles and Azure RBAC roles.**

Entra roles manage the directory; Azure RBAC manages Azure resources.

**152. What does Azure Key Vault store?**

Secrets, cryptographic keys and certificates.

**153. What is Microsoft Defender for Cloud?**

Security posture management and workload threat protection across Azure and other clouds.

**154. What is Microsoft Sentinel?**

A cloud-native SIEM with automated response for detecting and investigating threats.


### Data and Databases

**155. Compare Azure SQL Database, SQL Managed Instance and SQL Server on VMs.**

SQL Database is fully managed PaaS; Managed Instance offers near-full SQL Server compatibility; SQL on VMs gives OS control and most management work.

**156. Compare the DTU and vCore purchasing models.**

DTU bundles compute, IO and memory into units. vCore lets you choose compute and storage separately and use Hybrid Benefit.

**157. What are elastic pools?**

A shared resource pool for many databases whose peaks occur at different times.

**158. What consistency levels does Cosmos DB provide?**

Strong, bounded staleness, session (default), consistent prefix and eventual.

**159. How do you choose a Cosmos DB partition key?**

Choose a high-cardinality value that spreads storage and requests and appears in common queries.

**160. What are Request Units in Cosmos DB?**

A normalized throughput currency; a 1 KB point read costs about 1 RU.

**161. What is Azure Data Factory?**

A managed service for data integration pipelines that move and transform data.

**162. How do Microsoft Fabric and Azure Synapse Analytics relate?**

Fabric is a unified SaaS analytics platform and Microsoft's strategic direction; Synapse is the earlier PaaS analytics service, with migration paths to Fabric.


### Integration, Monitoring and DevOps

**163. Compare Service Bus, Event Grid, Event Hubs and Queue Storage.**

Service Bus for enterprise messaging; Event Grid for event routing; Event Hubs for high-volume streaming; Queue Storage for simple, cheap queues.

**164. What are Logic Apps, and how do they differ from Functions?**

Logic Apps are low-code workflows with many connectors. Functions are code-first.

**165. What is Azure API Management?**

A gateway for publishing, securing, throttling and documenting APIs.

**166. Explain Azure Monitor, Log Analytics and Application Insights.**

Monitor is the overall platform; Log Analytics queries logs; Application Insights provides application performance monitoring and tracing.

**167. What is KQL? Give an example of where you would use it.**

Kusto Query Language, used to query logs, for example counting failed requests by operation over the last hour.

**168. Compare ARM templates and Bicep.**

ARM templates are JSON. Bicep is a cleaner language that compiles to ARM.

**169. What are the main components of Azure DevOps?**

Boards, Repos, Pipelines, Test Plans and Artifacts.

**170. How does GitHub Actions authenticate to Azure without stored secrets?**

OpenID Connect federation: Entra ID trusts GitHub's token for a specific repository and branch or environment, and issues a short-lived token.


### Resilience, Cost and AI

**171. What is Azure Site Recovery?**

A disaster recovery service that replicates machines and orchestrates failover and failback.

**172. How does Azure Backup differ from Site Recovery?**

Backup keeps point-in-time copies to recover data; Site Recovery replicates running workloads to restore service quickly.

**173. How would you control costs with Azure Cost Management?**

Use cost analysis, budgets and alerts, tagging, rightsizing, shutdown schedules, reservations and Hybrid Benefit.

**174. What are the pillars of the Azure Well-Architected Framework?**

Reliability, security, cost optimization, operational excellence and performance efficiency.

**175. What is Microsoft Foundry used for?**

A platform for building, evaluating, deploying and governing AI apps and agents.

**176. How would you secure access to a model deployed through Azure OpenAI?**

Use Entra ID with managed identity instead of keys, private endpoints, least-privilege roles, content filters, rate limits and logging.


## Google Cloud Platform (GCP)


### Fundamentals

**177. Explain the organization, folder, project and resource hierarchy.**

Organization at the top, then optional folders, then projects, which contain resources.

**178. How are IAM policies inherited in Google Cloud?**

Allow policies set higher up are inherited, and effective access is their union. Deny policies can block it.

**179. Compare regions, zones and multi-regions.**

A region contains zones; a multi-region spans a large geography for services that replicate across it.

**180. What is a project ID, and how does it differ from a project number?**

The ID is a human-readable, globally unique name chosen at creation; the number is assigned by Google. Neither changes.

**181. How do billing accounts relate to projects?**

A project links to one billing account for paid use; one billing account can pay for many projects.

**182. Compare quotas and budgets.**

Quotas limit resource or API usage. Budgets track spend and alert but do not stop it by default.

**183. What is Cloud Shell?**

A browser-based shell with the gcloud CLI and common tools preinstalled.

**184. What are organization policy constraints?**

Centrally set guardrails on how resources may be configured, such as blocking external IPs.


### Compute

**185. What is Compute Engine, and what machine families does it offer?**

The VM service, with general-purpose (E, N, C series), compute-optimized (H), memory-optimized (M) and accelerator-optimized (A, G) families.

**186. What are custom machine types?**

VMs where you choose vCPU and memory on supported series, avoiding paying for an oversized preset.

**187. Compare sustained use and committed use discounts.**

Sustained use discounts apply automatically to some machine families for long monthly usage; committed use discounts require a 1 or 3 year commitment.

**188. What are Spot VMs, and which workloads suit them?**

Deeply discounted VMs that can be preempted with short notice. Suits batch, CI and fault-tolerant work.

**189. Compare managed and unmanaged instance groups.**

Managed groups create identical VMs from a template with autoscaling and autohealing. Unmanaged groups are just collections you maintain.

**190. What is live migration?**

Google moves a running VM to another host during maintenance, with minimal disruption. Some VMs, such as Spot, do not support it.

**191. Compare App Engine standard and flexible environments.**

Standard runs in a sandbox with fast scaling to zero; flexible runs containers on VMs with more runtime freedom and at least one instance.

**192. What is Cloud Run?**

A serverless platform for running containers that scales automatically, including to zero.

**193. Compare Cloud Run services, jobs and worker pools.**

Services handle requests; jobs run tasks to completion; worker pools run continuous pull-based background work.

**194. What are Cloud Run functions?**

Functions written as source code, deployed and run on Cloud Run with event triggers.

**195. Compare GKE Standard and Autopilot.**

Standard has you manage node pools and pay for nodes; Autopilot manages nodes for you and bills mainly by Pod requests.

**196. How does autoscaling work in GKE?**

Horizontal and Vertical Pod Autoscalers adjust Pods, the cluster autoscaler adjusts nodes, and node auto-provisioning creates pools.

**197. What is Workload Identity Federation for GKE?**

It lets Kubernetes service accounts access Google APIs through IAM without stored keys.


### Storage

**198. Compare Standard, Nearline, Coldline and Archive storage classes.**

Standard for hot data, then Nearline (30-day minimum), Coldline (90) and Archive (365). All offer millisecond access.

**199. How do Object Lifecycle Management and Autoclass differ?**

Lifecycle rules apply conditions you define; Autoclass moves objects between classes automatically based on access.

**200. Compare uniform and fine-grained bucket access control.**

Uniform uses IAM only; fine-grained also allows per-object ACLs. Uniform is recommended.

**201. What are signed URLs?**

Time-limited URLs granting access to an object without a Google account.

**202. Compare Persistent Disk, Hyperdisk and Local SSD.**

Persistent Disk is durable network block storage; Hyperdisk allows separately tuned performance; Local SSD is very fast but ephemeral.

**203. What is Filestore?**

Managed NFS file storage.

**204. How do dual-region and multi-region buckets differ?**

Dual-region uses two specific regions, with optional turbo replication; multi-region places data across a broad area chosen by Google.

**205. How would you move petabytes of data into Google Cloud?**

Use Transfer Appliance for offline shipping, or Storage Transfer Service over Interconnect if bandwidth allows.


### Networking

**206. Why is a Google Cloud VPC described as global?**

One VPC spans all regions; subnets are regional, so resources in different regions communicate privately without peering.

**207. Compare auto mode and custom mode VPC networks.**

Auto mode creates a subnet per region with preset ranges. Custom mode lets you define them and is preferred for production.

**208. How do firewall rules and firewall policies work?**

Stateful, prioritized allow or deny rules targeting tags, service accounts or all instances. Policies can apply them at organization, folder or network level.

**209. What is Shared VPC?**

A host project owns the network and service projects deploy into its subnets.

**210. Compare Shared VPC and VPC Network Peering.**

Shared VPC centralizes one network across projects; peering connects separate networks privately and is not transitive.

**211. What types of Cloud Load Balancing exist?**

Global and regional, external and internal, Application (Layer 7) and Network (Layer 4, proxy or passthrough) load balancers.

**212. What is Cloud NAT?**

Managed outbound internet access for resources without external IPs.

**213. Compare Private Google Access and Private Service Connect.**

Private Google Access lets private VMs reach Google APIs. Private Service Connect exposes Google or producer services through private endpoints.

**214. Compare Cloud Interconnect and Cloud VPN.**

Interconnect is dedicated or partner private connectivity; VPN is encrypted tunnels over the internet.

**215. What is Cloud Router, and how does it use BGP?**

A managed router that exchanges routes dynamically with BGP for VPN, Interconnect and NAT configuration.

**216. What is Cloud Armor?**

A WAF and DDoS protection service attached to load balancers.

**217. Compare the Premium and Standard network service tiers.**

Premium carries traffic on Google's backbone as far as possible; Standard uses the public internet more and costs less.


### Identity and Security

**218. Compare basic, predefined and custom IAM roles.**

Basic roles (Owner, Editor, Viewer) are broad; predefined roles are service-specific; custom roles contain permissions you pick.

**219. What is a service account, and why are its keys risky?**

An identity for workloads. A leaked key is a long-lived credential, so prefer attached identities or federation.

**220. What is service account impersonation?**

A principal temporarily obtains a service account's permissions using short-lived credentials, with audit logs.

**221. How does Workload Identity Federation work for external workloads?**

External identity tokens (AWS, Azure, OIDC) are exchanged for short-lived Google credentials through a workload identity pool.

**222. What are VPC Service Controls?**

Perimeters around Google services that reduce data exfiltration, even with valid credentials.

**223. What is Identity-Aware Proxy?**

A proxy that enforces identity and context-based access to applications and VMs without a VPN.

**224. Compare Google-managed, customer-managed and customer-supplied encryption keys.**

Google-managed keys are automatic; customer-managed keys are controlled by you in Cloud KMS; customer-supplied keys are provided by you with requests.

**225. What is Secret Manager?**

A managed store for API keys, passwords and certificates with versioning and IAM control.

**226. What does Security Command Center do?**

Finds misconfigurations, vulnerabilities and threats across the environment.


### Databases and Analytics

**227. Compare Cloud SQL, AlloyDB and Spanner.**

Cloud SQL is managed MySQL, PostgreSQL and SQL Server; AlloyDB is high-performance PostgreSQL-compatible; Spanner is horizontally scalable, globally distributed relational.

**228. How does Spanner provide strong consistency globally?**

Synchronous Paxos replication plus TrueTime timestamps give externally consistent transactions.

**229. What is TrueTime?**

Google's clock API that returns time with bounded uncertainty, using GPS and atomic clocks.

**230. How do you avoid hotspots in Bigtable row keys?**

Avoid monotonically increasing prefixes such as timestamps; lead with a well-distributed identifier and design for your scans.

**231. Compare Firestore and Bigtable.**

Firestore is a document database with rich queries and client sync; Bigtable is wide-column for massive, low-latency throughput.

**232. How does BigQuery separate storage and compute?**

Data sits in columnar distributed storage and independent compute workers read it over a fast network, so each scales separately.

**233. Compare partitioning and clustering in BigQuery.**

Partitioning splits a table by date or integer range to prune scans; clustering sorts data within by chosen columns.

**234. Compare BigQuery on-demand and capacity pricing.**

On-demand bills by data processed; capacity pricing bills for slot-hours, with editions and optional commitments.

**235. What are BigQuery slots?**

Units of compute that execute query stages.

**236. When would you use Dataflow or Dataproc?**

Dataflow is serverless Apache Beam for batch and streaming; Dataproc is managed Spark and Hadoop, good for migrating existing jobs.

**237. What is Memorystore?**

Managed in-memory service for Valkey, Redis and Memcached.


### Integration, Operations and AI

**238. Compare Pub/Sub push and pull subscriptions.**

Pull subscribers request messages and control flow; push sends them to an HTTPS endpoint.

**239. How does Pub/Sub handle retries, ordering and duplicate delivery?**

Unacknowledged messages are redelivered with optional backoff and dead-letter topics. Ordering keys keep order; delivery is at least once unless exactly-once is enabled on pull subscriptions.

**240. Compare Cloud Tasks, Pub/Sub and Eventarc.**

Cloud Tasks dispatches explicit tasks with rate control and scheduling; Pub/Sub broadcasts messages; Eventarc routes events from sources to targets.

**241. What is Cloud Composer?**

Managed Apache Airflow for workflow orchestration.

**242. What are Cloud Monitoring and Cloud Logging used for?**

Metrics, dashboards, alerting and uptime checks; and collecting, searching and analyzing logs.

**243. Compare the types of Cloud Audit Logs.**

Admin Activity, Data Access, System Event and Policy Denied. Most Data Access logs must be enabled.

**244. How do log sinks work?**

They filter log entries and route them to destinations such as Cloud Storage, BigQuery or Pub/Sub.

**245. What is Cloud Build, and how does it work with Artifact Registry and Cloud Deploy?**

Cloud Build builds and tests, Artifact Registry stores artifacts, and Cloud Deploy promotes releases across environments.

**246. What is Vertex AI (now part of Gemini Enterprise Agent Platform) used for?**

Building, tuning, deploying and monitoring ML models and generative AI agents.

**247. What is BigQuery ML?**

Training and running ML models inside BigQuery using SQL.


## Cross-Cloud, DevOps and Operations


### Service Comparisons

**248. Compare EC2, Azure Virtual Machines and Compute Engine.**

All are IaaS VMs. They differ in instance families, discount models and networking; Compute Engine offers custom sizes and Azure offers Windows licensing benefits.

**249. Compare Lambda, Azure Functions and Cloud Run functions.**

All are event-driven serverless functions. Differences are in triggers, hosting plans, time limits and concurrency; Cloud Run functions can serve many requests per instance.

**250. Compare EKS, AKS and GKE.**

All are managed Kubernetes. GKE is known for Autopilot and automation, AKS for Entra integration, EKS for AWS integration.

**251. Compare S3, Blob Storage and Cloud Storage.**

All are durable object stores with tiers and lifecycle rules. Azure organizes blobs under storage accounts and containers.

**252. Compare VPC design across AWS, Azure and GCP.**

AWS VPCs and Azure VNets are regional; Google VPCs are global. AWS subnets are zonal, while Azure and Google subnets span zones.

**253. Compare IAM models across the three providers.**

AWS centers on policies and roles per account; Azure uses Entra ID with scoped role assignments; Google binds roles to principals on a resource hierarchy.

**254. Compare DynamoDB, Cosmos DB and Firestore.**

All are managed NoSQL. DynamoDB is key-value and document, Cosmos DB offers multiple APIs and five consistency levels, Firestore emphasizes documents and client sync.

**255. Compare Redshift, Fabric and BigQuery.**

All run large-scale analytics. BigQuery is serverless by default, Redshift offers provisioned or serverless, Fabric is a unified SaaS platform.

**256. Compare SQS/SNS, Service Bus and Pub/Sub.**

SQS plus SNS splits queuing and fan-out; Service Bus offers queues and topics with sessions and transactions; Pub/Sub is one global publish-subscribe service.

**257. How do the three providers' discount programs differ?**

AWS uses Savings Plans, Reserved Instances and Spot; Azure adds Hybrid Benefit to reservations and savings plans; Google has sustained and committed use discounts and Spot.


### Kubernetes and Containers

**258. What are Pods, Deployments, Services and Ingress?**

A Pod is the smallest deployable unit; a Deployment manages replicas; a Service gives stable networking; Ingress routes external HTTP traffic.

**259. Compare Deployments, StatefulSets and DaemonSets.**

Deployments for stateless apps; StatefulSets for stable identity and storage; DaemonSets run a Pod on each eligible node.

**260. How do resource requests and limits affect scheduling?**

Requests are used to place Pods; limits cap usage. Exceeding a memory limit kills the container; CPU is throttled.

**261. Compare liveness, readiness and startup probes.**

Liveness restarts a stuck container; readiness controls traffic; startup protects slow-starting apps from early liveness checks.

**262. How do you troubleshoot a pod in CrashLoopBackOff?**

Check describe output, events and previous logs, then exit code, config, secrets, probes and memory limits.

**263. How do Horizontal Pod, Vertical Pod and Cluster Autoscalers differ?**

HPA changes replica count, VPA changes resource requests, and Cluster Autoscaler changes node count.

**264. How do you reduce container image size and attack surface?**

Use minimal base images and multi-stage builds, run as non-root, scan images and patch dependencies.

**265. How do you manage secrets securely in Kubernetes?**

Use an external secret manager with workload identity, encrypt etcd and restrict RBAC. Base64 is not encryption.


### Infrastructure as Code and CI/CD

**266. What is infrastructure as code, and why use it?**

Defining infrastructure in version-controlled files, giving repeatability, review and automation.

**267. What is Terraform state, and how do you protect it?**

A record mapping configuration to real resources. Store it remotely with locking, encryption, versioning and restricted access.

**268. What is configuration drift, and how do you detect it?**

Real resources differing from declared configuration. Detect it with scheduled plans or provider drift tools.

**269. How do you structure Terraform for multiple environments?**

Use reusable modules with separate state and variables per environment, ideally separate accounts or projects.

**270. Compare blue-green, canary and rolling deployments.**

Blue-green switches between two environments; canary shifts a small share first; rolling replaces instances in batches.

**271. What is GitOps?**

Git holds the desired state and an agent such as Argo CD or Flux reconciles the environment to it.

**272. How do you roll back a failed database migration?**

Prefer backward-compatible expand-and-contract changes. Otherwise run a tested down migration or restore to a point in time, accounting for new writes.


### Reliability, Security and Cost

**273. What are the golden signals of monitoring?**

Latency, traffic, errors and saturation.

**274. What is an error budget?**

The allowed unreliability under an SLO. A 99.9% target over 30 days allows about 43 minutes.

**275. Compare logs, metrics and traces.**

Logs are event records, metrics are numeric time series, traces follow a request across services.

**276. What are retries with exponential backoff and jitter?**

Retrying with increasing delays plus randomness, so clients do not retry in lockstep. Limit attempts.

**277. What is idempotency, and why does it matter in distributed systems?**

Repeating an operation has the same effect as doing it once, which makes retries safe.

**278. How do circuit breakers prevent cascading failures?**

They stop calls to a failing dependency for a period, then test recovery with limited requests.

**279. What is FinOps?**

A practice where engineering, finance and business share responsibility for cloud value and cost.

**280. What are the 6 or 7 Rs of cloud migration?**

Rehost, replatform, repurchase, refactor, retire, retain and, in AWS's seven, relocate.


## Scenario-Based Questions


### Design

**281. Design a highly available three-tier web app on AWS.**

Route 53 and CloudFront, ALB across zones, auto-scaled app tier in private subnets, Multi-AZ Aurora, caching, WAF, backups and monitoring.

**282. Design a globally distributed e-commerce platform on Azure.**

Front Door with WAF, App Service or AKS in several regions, Cosmos DB with multi-region replication, Service Bus for orders, and caching.

**283. Design a real-time analytics pipeline on GCP.**

Pub/Sub ingestion, Dataflow processing with a dead-letter path, BigQuery storage and Looker dashboards.

**284. Design a serverless image-processing system on any cloud.**

Upload to object storage, emit an event, queue it, process with functions, store output and metadata, serve through a CDN. Make processing idempotent.

**285. How would you migrate a large on-premises database with minimal downtime?**

Assess, convert the schema if needed, do a full load, replicate changes continuously, validate, then cut over briefly with a rollback plan.

**286. How would you design active-active across two regions and handle write conflicts?**

Run both regions with global routing and replication. Avoid conflicts by giving each record a home region, or resolve them with defined merge rules.

**287. How would you design a multi-tenant SaaS platform with tenant isolation?**

Choose pooled, siloed or hybrid isolation; carry tenant identity through every layer; enforce it in data access; meter usage and limit noisy tenants.

**288. How would you build a secure retrieval-augmented generation (RAG) application?**

Ingest and chunk documents, create embeddings, retrieve with per-user permission filtering, ground the model, guard against prompt injection, and evaluate and log.


### Troubleshooting

**289. You cannot SSH into a cloud VM. What do you check?**

Instance state, public IP or access path, route table, firewall rules, port 22, key and username, the SSH service, and console logs.

**290. Your load balancer returns 502 errors. How do you investigate?**

Check backend health, application logs, listening ports, firewall rules, timeouts, TLS settings and response format.

**291. An application in a private subnet cannot reach the internet. Why might that be?**

Missing NAT route, NAT in the wrong subnet, blocked egress rules, DNS failure or NAT port exhaustion.

**292. Your cloud bill doubled overnight. What do you do?**

Find the service, region and resource in billing data, check for compromise, stop the waste, then add budgets and anomaly alerts.

**293. Database CPU is at 100% during peak traffic. How do you respond?**

Find the costly queries, add indexes, cache, offload reads to replicas, limit connections and scale up if needed.

**294. A serverless function keeps timing out when calling a database. What do you check?**

Network path and firewall rules, DNS, connection pool exhaustion, slow queries and timeout settings.

**295. An access key was pushed to a public repository. What are your first steps?**

Revoke or rotate the key immediately, review audit logs for misuse, remove rogue resources, then clean history and add secret scanning.

**296. A whole region goes down. How do you execute failover and failback?**

Declare the incident, confirm replica state, promote the secondary, redirect traffic and verify. Fail back only after resyncing data, in a planned window.


### Senior and Behavioral

**297. How do you choose between a managed service and a self-hosted one?**

Prefer managed unless you need control, portability or features it lacks, or it costs more at your scale including operations effort.

**298. How do you evaluate the risk of vendor lock-in?**

Identify proprietary dependencies, estimate migration cost including data egress, and compare that with the value the service gives.

**299. When is a multi-cloud strategy justified, and when is it not?**

Justified by regulation, acquisitions or a specific best service. Otherwise it adds skills, tooling and security overhead.

**300. How would you connect workloads running in AWS, Azure and GCP privately?**

Use site-to-site VPNs or private interconnects, often through a colocation hub, with non-overlapping addressing and consistent DNS.

**301. How do you set up single sign-on across multiple cloud providers?**

Use one identity provider, federate with SAML or OIDC, provision with SCIM and map groups to roles.

**302. How do you design a non-overlapping IP address plan across clouds?**

Allocate a central CIDR plan with separate blocks per cloud, region and environment, leaving room to grow.

**303. How do data egress charges influence architecture decisions?**

Keep chatty components and data together, cache at the edge and limit cross-region and cross-cloud transfer.

**304. How do you meet data residency requirements?**

Choose compliant regions, restrict resource locations by policy, and check where backups, logs and support data go.

**305. How would you test a disaster recovery plan?**

Set RTO and RPO, run scheduled drills including real failover and restores, measure results and fix gaps.

**306. How do you run a blameless postmortem?**

Write a factual timeline, find contributing system causes rather than blaming people, and assign tracked actions.

**307. Describe a production incident you handled. What did you change afterwards?**

Sample structure: state the impact, your role, how you diagnosed and fixed it, and the lasting prevention you added. Use a real example.

**308. Describe a time you reduced cloud costs. How did you measure the result?**

Sample structure: give the baseline, the actions, the measured saving and any trade-off. Use your real figures.

**309. Describe an architecture decision you would make differently today.**

Sample structure: describe the context and decision, what you learned later, and what you would do now.

**310. How do you explain a technical trade-off to a non-technical stakeholder?**

Frame options in terms of cost, risk, time and user impact, avoid jargon and give a recommendation.

