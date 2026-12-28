# 1. Microsoft Azure

## Interview questions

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
