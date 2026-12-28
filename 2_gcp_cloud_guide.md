# 2. Google Cloud (GCP) Guide

# Part A: Theory

## Resource hierarchy
Organization → Folders → Projects → Resources

- **Project:** the main unit for APIs, permissions, quotas and billing linkage.
- **Billing account:** pays for one or more projects.
- IAM permissions granted higher up are inherited lower down.

## Global infrastructure
Regions contain zones. Some resources are zonal (VMs), some regional (subnets) and some global (VPC networks).

## Core services

| Area | Services | Use |
|---|---|---|
| Compute | Compute Engine | Virtual machines |
| Serverless | Cloud Run, Cloud Run functions, App Engine | Containers, functions, apps |
| Containers | GKE | Managed Kubernetes |
| Storage | Cloud Storage, Persistent Disk, Filestore | Object, block, file |
| Databases | Cloud SQL, AlloyDB, Spanner, Firestore, Bigtable | Relational and NoSQL |
| Analytics | BigQuery, Dataflow | Warehouse and pipelines |
| Messaging | Pub/Sub | Asynchronous events |
| Network | VPC, Cloud Load Balancing, Cloud CDN, Cloud NAT | Connectivity and traffic |
| Operations | Cloud Monitoring, Cloud Logging, Cloud Trace | Observability |

## Identity and security
- **IAM:** principals get **roles** (sets of permissions) on resources.
- **Role types:** basic (broad, avoid in production), predefined, custom.
- **Service account:** identity for applications. Prefer attaching it to the resource over downloading key files.
- **Secret Manager** stores secrets; **Cloud KMS** manages encryption keys.

## Storage classes

| Class | Typical access |
|---|---|
| Standard | Frequent |
| Nearline | About once a month |
| Coldline | About once a quarter |
| Archive | Less than once a year |

Colder classes cost less to store but more to access, and have minimum storage durations.

# Part B: Practical

> Labs can cost money. Use a new practice project, set a budget alert and delete resources afterwards.

## Lab 0: Setup

```bash
gcloud auth login
export PROJECT=my-lab-$RANDOM
export REGION=asia-south1
export ZONE=asia-south1-a
gcloud projects create $PROJECT
gcloud config set project $PROJECT
# Link a billing account to the project in the console, then:
gcloud services enable compute.googleapis.com run.googleapis.com \
  cloudbuild.googleapis.com artifactregistry.googleapis.com \
  pubsub.googleapis.com firestore.googleapis.com \
  sqladmin.googleapis.com bigquery.googleapis.com container.googleapis.com
```

## Lab 1: Cloud Storage and IAM

```bash
gcloud storage buckets create gs://$PROJECT-files --location=$REGION \
  --uniform-bucket-level-access
echo "hello gcp" > hello.txt
gcloud storage cp hello.txt gs://$PROJECT-files/
gcloud storage ls gs://$PROJECT-files/

gcloud iam service-accounts create reader
gcloud storage buckets add-iam-policy-binding gs://$PROJECT-files \
  --member="serviceAccount:reader@$PROJECT.iam.gserviceaccount.com" \
  --role="roles/storage.objectViewer"
```

## Lab 2: VPC and web server

```bash
gcloud compute networks create lab-vpc --subnet-mode=custom
gcloud compute networks subnets create lab-subnet \
  --network=lab-vpc --region=$REGION --range=10.0.1.0/24
gcloud compute firewall-rules create lab-http --network=lab-vpc \
  --allow=tcp:80 --source-ranges=0.0.0.0/0 --target-tags=web

gcloud compute instances create vm-web --zone=$ZONE --machine-type=e2-micro \
  --subnet=lab-subnet --tags=web \
  --image-family=debian-12 --image-project=debian-cloud \
  --metadata=startup-script='#!/bin/bash
apt-get update && apt-get install -y nginx'

gcloud compute instances describe vm-web --zone=$ZONE \
  --format='value(networkInterfaces[0].accessConfigs[0].natIP)'
```

## Lab 3: Cloud Run (container)

In a new folder, `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.get("/")
def home():
    return {"cloud": "gcp"}
```

`requirements.txt`:

```text
flask
gunicorn
```

`Dockerfile`:

```dockerfile
FROM python:3.13-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY app.py .
CMD exec gunicorn -b 0.0.0.0:${PORT:-8080} app:app
```

```bash
gcloud run deploy lab-api --source . --region=$REGION --allow-unauthenticated
```

`--allow-unauthenticated` makes the service public.

## Lab 4: Cloud Run function

In a new folder, `main.py`:

```python
import functions_framework

@functions_framework.http
def hello(request):
    name = request.args.get("name", "world")
    return f"Hello, {name}"
```

`requirements.txt`:

```text
functions-framework
```

```bash
gcloud run deploy hello-fn --source . --function hello \
  --base-image python313 --region=$REGION --allow-unauthenticated
```

## Lab 5: Pub/Sub

```bash
gcloud pubsub topics create orders
gcloud pubsub subscriptions create orders-sub --topic=orders
gcloud pubsub topics publish orders --message='{"order_id": 1}'
gcloud pubsub subscriptions pull orders-sub --auto-ack --limit=1
```

## Lab 6: Firestore

```bash
gcloud firestore databases create --location=$REGION
gcloud auth application-default login
pip install google-cloud-firestore
```

```python
from google.cloud import firestore

db = firestore.Client()
db.collection("users").document("asha").set({"name": "Asha", "city": "Pune"})
print(db.collection("users").document("asha").get().to_dict())
```

## Lab 7: Cloud SQL and BigQuery

```bash
gcloud sql instances create lab-pg --database-version=POSTGRES_17 \
  --edition=enterprise --tier=db-f1-micro --region=$REGION
gcloud sql databases create shop --instance=lab-pg
gcloud sql users set-password postgres --instance=lab-pg --prompt-for-password
gcloud sql connect lab-pg --user=postgres --database=shop   # needs psql

bq query --use_legacy_sql=false '
SELECT name, SUM(number) AS total
FROM `bigquery-public-data.usa_names.usa_1910_2013`
GROUP BY name ORDER BY total DESC LIMIT 5'
```

## Lab 8: GKE

```bash
gcloud container clusters create-auto lab-gke --region=$REGION
kubectl create deployment web --image=nginx:1.28
kubectl expose deployment web --port=80 --type=LoadBalancer
kubectl get service web --watch
kubectl delete service web
gcloud container clusters delete lab-gke --region=$REGION
```

## Lab 9: Terraform

```hcl
terraform {
  required_providers {
    google = { source = "hashicorp/google", version = "~> 7.0" }
  }
}

variable "project_id" { type = string }

provider "google" {
  project = var.project_id
  region  = "asia-south1"
}

resource "google_storage_bucket" "tf" {
  name                        = "${var.project_id}-tf-demo"
  location                    = "ASIA-SOUTH1"
  uniform_bucket_level_access = true
  public_access_prevention    = "enforced"
}
```

```bash
terraform init
terraform apply -var="project_id=$PROJECT"
terraform destroy -var="project_id=$PROJECT"
```

## Cleanup

Deleting the practice project removes its resources. Check the project ID first.

```bash
gcloud projects delete $PROJECT
```

# Part C: Interview questions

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
