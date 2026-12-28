# Cloud Guide: Practical (AWS)

> **Cost warning:** these labs can create billable resources. Check your account's free plan or credits, set a budget alert first, and run the cleanup step after every lab.

**You need:** an AWS account, AWS CLI v2, Docker, Terraform, AWS SAM CLI and kubectl (with kind for a local cluster).

## Lab 0: Setup

Avoid root access keys. Prefer temporary credentials through IAM Identity Center.

```bash
aws configure sso
export AWS_PROFILE=my-dev-profile
export AWS_REGION=ap-south-1
aws sts get-caller-identity
```

Create a budget alert in the console: Billing and Cost Management → Budgets.

## Lab 1: S3 storage

```bash
BUCKET=lab-$(aws sts get-caller-identity --query Account --output text)-$RANDOM
aws s3 mb s3://$BUCKET
echo "hello cloud" > hello.txt
aws s3 cp hello.txt s3://$BUCKET/
aws s3 ls s3://$BUCKET/
aws s3 presign s3://$BUCKET/hello.txt --expires-in 300   # temporary private link

# Cleanup
aws s3 rm s3://$BUCKET --recursive && aws s3 rb s3://$BUCKET
```

## Lab 2: IAM least privilege

`read-policy.json` (replace the bucket name):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    { "Effect": "Allow", "Action": "s3:ListBucket",
      "Resource": "arn:aws:s3:::YOUR-BUCKET" },
    { "Effect": "Allow", "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::YOUR-BUCKET/*" }
  ]
}
```

```bash
aws iam create-policy --policy-name LabS3Read --policy-document file://read-policy.json
```

Note that listing applies to the bucket ARN and reading applies to the object ARN.

## Lab 3: VPC and web server with Terraform

`main.tf`:

```hcl
terraform {
  required_providers {
    aws = { source = "hashicorp/aws", version = "~> 6.0" }
  }
}

provider "aws" {
  region = "ap-south-1"
}

data "aws_availability_zones" "up" {
  state = "available"
}

data "aws_ssm_parameter" "al2023" {
  name = "/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64"
}

resource "aws_vpc" "lab" {
  cidr_block = "10.0.0.0/16"
  tags       = { Name = "lab-vpc" }
}

resource "aws_subnet" "public" {
  vpc_id                  = aws_vpc.lab.id
  cidr_block              = "10.0.1.0/24"
  availability_zone       = data.aws_availability_zones.up.names[0]
  map_public_ip_on_launch = true
}

resource "aws_internet_gateway" "gw" {
  vpc_id = aws_vpc.lab.id
}

resource "aws_route_table" "public" {
  vpc_id = aws_vpc.lab.id
  route {
    cidr_block = "0.0.0.0/0"
    gateway_id = aws_internet_gateway.gw.id
  }
}

resource "aws_route_table_association" "public" {
  subnet_id      = aws_subnet.public.id
  route_table_id = aws_route_table.public.id
}

resource "aws_security_group" "web" {
  name   = "lab-web"
  vpc_id = aws_vpc.lab.id

  ingress {
    from_port   = 80
    to_port     = 80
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

resource "aws_instance" "web" {
  ami                    = data.aws_ssm_parameter.al2023.value
  instance_type          = "t3.micro"
  subnet_id              = aws_subnet.public.id
  vpc_security_group_ids = [aws_security_group.web.id]

  user_data = <<-EOF
    #!/bin/bash
    dnf install -y nginx
    echo "Hello from Terraform" > /usr/share/nginx/html/index.html
    systemctl enable --now nginx
  EOF

  depends_on = [aws_route_table_association.public]
  tags       = { Name = "lab-web" }
}

output "url" {
  value = "http://${aws_instance.web.public_ip}"
}
```

```bash
terraform init
terraform fmt && terraform validate
terraform plan
terraform apply
# wait a minute, then open the URL
terraform destroy
```

Port 22 is closed on purpose. For shell access, use Session Manager with an instance role.

## Lab 4: Serverless API (Lambda, API Gateway, DynamoDB)

`template.yaml`:

```yaml
AWSTemplateFormatVersion: '2010-09-09'
Transform: AWS::Serverless-2016-10-31

Resources:
  NotesTable:
    Type: AWS::Serverless::SimpleTable
    Properties:
      PrimaryKey: { Name: id, Type: String }

  NotesFn:
    Type: AWS::Serverless::Function
    Properties:
      CodeUri: src/
      Handler: app.handler
      Runtime: python3.13
      Environment:
        Variables:
          TABLE: !Ref NotesTable
      Policies:
        - DynamoDBCrudPolicy:
            TableName: !Ref NotesTable
      Events:
        Create:
          Type: HttpApi
          Properties: { Path: /notes, Method: post }
        Read:
          Type: HttpApi
          Properties: { Path: '/notes/{id}', Method: get }

Outputs:
  ApiUrl:
    Value: !Sub https://${ServerlessHttpApi}.execute-api.${AWS::Region}.amazonaws.com
```

`src/app.py`:

```python
import json
import os
import uuid

import boto3

table = boto3.resource("dynamodb").Table(os.environ["TABLE"])

def reply(status, body):
    return {"statusCode": status,
            "headers": {"content-type": "application/json"},
            "body": json.dumps(body)}

def handler(event, context):
    method = event["requestContext"]["http"]["method"]

    if method == "POST":
        try:
            text = json.loads(event.get("body") or "{}")["text"]
        except (ValueError, KeyError, TypeError):
            return reply(400, {"error": "send JSON with a 'text' field"})
        item = {"id": str(uuid.uuid4()), "text": str(text)}
        table.put_item(Item=item)
        return reply(201, item)

    note_id = event["pathParameters"]["id"]
    item = table.get_item(Key={"id": note_id}).get("Item")
    return reply(200, item) if item else reply(404, {"error": "not found"})
```

```bash
sam build
sam deploy --guided
curl -X POST "$API_URL/notes" -d '{"text":"first note"}'
curl "$API_URL/notes/<id>"
sam delete
```

This lab API has no authentication. Add an authorizer before using it for real data.

## Lab 5: Containers

`app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.get("/")
def home():
    return {"status": "ok"}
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
RUN useradd -r appuser
USER appuser
EXPOSE 8000
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]
```

```bash
docker build -t lab-api:1.0 .
docker run --rm -p 8000:8000 lab-api:1.0
curl localhost:8000
```

For real projects, pin dependency versions.

## Lab 6: Kubernetes (local)

`k8s.yaml`:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: lab-api
spec:
  replicas: 3
  selector:
    matchLabels: { app: lab-api }
  template:
    metadata:
      labels: { app: lab-api }
    spec:
      containers:
        - name: api
          image: lab-api:1.0
          ports: [{ containerPort: 8000 }]
          readinessProbe:
            httpGet: { path: /, port: 8000 }
          resources:
            requests: { cpu: 100m, memory: 128Mi }
            limits: { memory: 256Mi }
---
apiVersion: v1
kind: Service
metadata:
  name: lab-api
spec:
  selector: { app: lab-api }
  ports: [{ port: 80, targetPort: 8000 }]
```

```bash
kind create cluster
kind load docker-image lab-api:1.0
kubectl apply -f k8s.yaml
kubectl rollout status deployment/lab-api
kubectl port-forward service/lab-api 8080:80
kubectl scale deployment/lab-api --replicas=5
kind delete cluster
```

## Lab 7: CI/CD with GitHub Actions

`.github/workflows/deploy.yml`:

```yaml
name: deploy
on:
  push:
    branches: [main]

permissions:
  id-token: write
  contents: read

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: ${{ secrets.AWS_ROLE_ARN }}
          aws-region: ap-south-1
      - uses: aws-actions/setup-sam@v2
      - run: sam build
      - run: >
          sam deploy --stack-name notes-api --resolve-s3
          --capabilities CAPABILITY_IAM
          --no-confirm-changeset --no-fail-on-empty-changeset
```

This uses OIDC, so no access keys are stored. First create the GitHub OIDC provider in IAM and a role whose trust policy is limited to your repository and branch.

## Lab 8: Managed database (RDS)

```bash
aws rds create-db-instance \
  --db-instance-identifier lab-pg \
  --engine postgres \
  --db-instance-class db.t4g.micro \
  --allocated-storage 20 \
  --master-username dbadmin \
  --manage-master-user-password \
  --storage-encrypted \
  --no-publicly-accessible

aws rds wait db-instance-available --db-instance-identifier lab-pg

# Cleanup
aws rds delete-db-instance --db-instance-identifier lab-pg \
  --skip-final-snapshot --delete-automated-backups
```

The instance is private, so connect from a resource inside the same VPC. Skip the final snapshot only for throwaway data.

## Lab 9: Monitoring

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name lab-high-cpu \
  --namespace AWS/EC2 --metric-name CPUUtilization \
  --dimensions Name=InstanceId,Value=i-REPLACE_ME \
  --statistic Average --period 300 --evaluation-periods 2 \
  --threshold 80 --comparison-operator GreaterThanThreshold

aws cloudwatch delete-alarms --alarm-names lab-high-cpu
```

Add `--alarm-actions <SNS topic ARN>` to receive notifications.

## Practice projects
1. Add delete and update routes to the notes API.
2. Extend Lab 3 with a load balancer and an Auto Scaling group across two zones.
3. Deploy the container to ECS Fargate.
4. Move Terraform state to an encrypted S3 backend with locking.
