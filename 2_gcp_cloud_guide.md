# 2. Google Cloud (GCP) 

## Interview questions

**1. What is a project in GCP?**
The container that organizes resources, APIs, IAM and billing linkage.

**2. User account vs service account?**
A user account represents a person. A service account represents an application or workload.

**3. Cloud Run vs GKE vs Compute Engine?**
Cloud Run runs containers without managing servers. GKE gives Kubernetes control. Compute Engine gives full VM control.

**4. Cloud SQL vs Spanner?**
Cloud SQL is managed MySQL, PostgreSQL and SQL Server. Spanner is horizontally scalable with strong consistency.

**5. Bigtable vs BigQuery?**
Bigtable serves low-latency key-based reads and writes. BigQuery runs analytical SQL over large datasets.

**6. How do you reduce BigQuery cost?**
Select only needed columns, partition and cluster tables, and set query byte limits.

**7. Push vs pull subscriptions?**
Push sends messages to an endpoint. With pull, the subscriber requests them.

**8. Can a message be delivered twice in Pub/Sub?**
Yes, by default delivery is at least once, so consumers should be idempotent.

**9. How is a GCP VPC different from an AWS VPC?**
A GCP VPC is global with regional subnets. An AWS VPC is regional with zonal subnets.
