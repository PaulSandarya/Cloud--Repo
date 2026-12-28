# 1. Microsoft Azure Guide

# Part A: Theory

## Resource hierarchy
Management groups → Subscriptions → Resource groups → Resources

- **Subscription:** billing and quota boundary.
- **Resource group:** container for resources that share a lifecycle. Deleting it deletes its contents.
- **Azure Resource Manager (ARM):** the management layer behind the portal, CLI and templates.
- **Bicep:** Azure's concise infrastructure-as-code language, compiled to ARM templates.

## Global infrastructure
Regions contain datacentres. Many regions offer **Availability Zones**. Some regions are paired for disaster recovery features.

## Core services

| Area | Services | Use |
|---|---|---|
| Compute | Virtual Machines, Scale Sets | Full OS control |
| Web and serverless | App Service, Functions | Hosted apps and event code |
| Containers | Container Apps, AKS | Simple containers or full Kubernetes |
| Storage | Blob, Files, Queue, Table, Managed Disks | Objects, shares, messages, disks |
| Databases | Azure SQL, Azure Database for PostgreSQL, Cosmos DB | Relational and NoSQL |
| Network | VNet, NSG, Load Balancer, Application Gateway, Front Door | Isolation and traffic |
| Integration | Service Bus, Event Grid, Event Hubs | Messages, events, streams |
| Operations | Azure Monitor, Log Analytics, Application Insights | Metrics, logs, traces |

## Identity and security
- **Microsoft Entra ID** (formerly Azure AD) handles identities.
- **Azure RBAC** grants a role to a principal at a scope; lower scopes inherit it.
- **Managed identity** lets a service authenticate without stored secrets.
- **Key Vault** holds secrets, keys and certificates.
- **Azure Policy** enforces rules on resources; RBAC controls who can act.

## Storage redundancy and tiers

| Option | Copies are kept |
|---|---|
| LRS | In one datacentre |
| ZRS | Across zones in a region |
| GRS | In the primary and a secondary region |
| GZRS | Across zones, plus a secondary region |

Blob access tiers: Hot, Cool, Cold, Archive.

# Part B: Practical

> Labs can cost money. Set a budget in Cost Management and delete the resource group afterwards. VM sizes and services vary by region and subscription.

## Lab 0: Setup

```bash
az login
az account show
RG=rg-lab
LOC=centralindia
az group create --name $RG --location $LOC
```

## Lab 1: Blob storage

```bash
SA=lab$RANDOM$RANDOM
az storage account create -n $SA -g $RG -l $LOC --sku Standard_LRS \
  --allow-blob-public-access false

az role assignment create \
  --assignee $(az ad signed-in-user show --query id -o tsv) \
  --role "Storage Blob Data Contributor" \
  --scope $(az storage account show -n $SA -g $RG --query id -o tsv)
# Role assignments can take a few minutes to apply

az storage container create --account-name $SA -n files --auth-mode login
echo "hello azure" > hello.txt
az storage blob upload --account-name $SA -c files -n hello.txt -f hello.txt --auth-mode login
az storage blob list --account-name $SA -c files --auth-mode login -o table
```

## Lab 2: Virtual machine with Nginx

`cloud-init.yaml`:

```yaml
#cloud-config
packages:
  - nginx
```

```bash
az vm create -g $RG -n vm-web --image Ubuntu2404 --size Standard_B1s \
  --admin-username azureuser --generate-ssh-keys \
  --nsg-rule NONE --custom-data cloud-init.yaml
az vm open-port -g $RG -n vm-web --port 80
az vm show -d -g $RG -n vm-web --query publicIps -o tsv
```

Open `http://<public-ip>` after a few minutes.

## Lab 3: Azure Functions (needs Functions Core Tools)

```bash
func init fn --python -m V2
cd fn
```

`function_app.py`:

```python
import azure.functions as func

app = func.FunctionApp()

@app.route(route="hello", auth_level=func.AuthLevel.FUNCTION)
def hello(req: func.HttpRequest) -> func.HttpResponse:
    name = req.params.get("name", "world")
    return func.HttpResponse(f"Hello, {name}")
```

```bash
FUNC=func-lab-$RANDOM
az functionapp create -g $RG -n $FUNC --storage-account $SA \
  --flexconsumption-location $LOC --runtime python --runtime-version 3.12
func azure functionapp publish $FUNC
cd ..
```

Copy the function URL with its key from the portal to test it.

## Lab 4: Container Apps

In a folder with `app.py`:

```python
from flask import Flask

app = Flask(__name__)

@app.get("/")
def home():
    return {"cloud": "azure"}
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
CMD ["gunicorn", "-b", "0.0.0.0:8000", "app:app"]
```

```bash
az containerapp up -n lab-api -g $RG -l $LOC --source . \
  --ingress external --target-port 8000
```

## Lab 5: Azure SQL (serverless)

```bash
SQL=sql-lab-$RANDOM
az sql server create -g $RG -n $SQL -l $LOC --enable-ad-only-auth \
  --external-admin-principal-type User \
  --external-admin-name "$(az ad signed-in-user show --query userPrincipalName -o tsv)" \
  --external-admin-sid "$(az ad signed-in-user show --query id -o tsv)"
az sql db create -g $RG -s $SQL -n shop --edition GeneralPurpose \
  --compute-model Serverless --family Gen5 --capacity 1 --auto-pause-delay 60
```

To query it, add a firewall rule for your IP and use the portal query editor.

```sql
CREATE TABLE products (id INT IDENTITY PRIMARY KEY, name NVARCHAR(100), price DECIMAL(10,2));
INSERT INTO products (name, price) VALUES (N'Keyboard', 1500);
SELECT TOP 10 * FROM products;
```

## Lab 6: Bicep

`main.bicep`:

```bicep
param location string = resourceGroup().location
param name string = 'st${uniqueString(resourceGroup().id)}'

resource storage 'Microsoft.Storage/storageAccounts@2023-05-01' = {
  name: name
  location: location
  sku: { name: 'Standard_LRS' }
  kind: 'StorageV2'
  properties: {
    allowBlobPublicAccess: false
    minimumTlsVersion: 'TLS1_2'
  }
}

output storageName string = storage.name
```

```bash
az deployment group what-if -g $RG -f main.bicep
az deployment group create -g $RG -f main.bicep
```

## Cleanup

```bash
az group delete --name $RG --yes
```

# Part C: Interview questions

**1. What is a resource group?**
A logical container for managing related resources together.

**2. Azure RBAC vs Entra roles?**
Azure RBAC controls Azure resources. Entra roles control directory tasks such as managing users.

**3. System-assigned vs user-assigned managed identity?**
System-assigned is tied to one resource's lifecycle. User-assigned is standalone and reusable.

**4. NSG vs Azure Firewall?**
An NSG filters traffic at subnet or network interface level. Azure Firewall is a central managed firewall with richer rules.

**5. Load Balancer vs Application Gateway vs Front Door?**
Load Balancer is layer 4. Application Gateway is regional layer 7. Front Door is global layer 7 at the edge.

**6. Service Bus vs Event Grid vs Event Hubs?**
Service Bus for business messages, Event Grid for event notifications, Event Hubs for high-volume streams.

**7. Stopped vs deallocated VM?**
A VM stopped only from inside the OS is still billed for compute. Deallocating stops compute charges; disks are still billed.

**8. What matters most in Cosmos DB design?**
The partition key: choose even distribution and match common queries. Also pick a suitable consistency level.

**9. A web app cannot read Key Vault. What do you check?**
Managed identity enabled, correct role or access policy, Key Vault network rules and the secret reference.
