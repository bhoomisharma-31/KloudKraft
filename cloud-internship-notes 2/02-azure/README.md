# Microsoft Azure

## Core concepts
| Concept | What it is |
|---|---|
| **Subscription** | Billing and access boundary |
| **Resource Group** | Folder that holds related resources; deleting it deletes everything inside |
| **Region** | Location of resources (e.g. Central India) |
| **Virtual Machine** | Compute instance |
| **Virtual Network (VNet)** | Private network with subnets |
| **Network Security Group (NSG)** | Firewall rules for a subnet or NIC |
| **Storage Account** | Blobs, files, queues, tables |
| **Microsoft Entra ID** | Identity (formerly Azure Active Directory) |
| **Azure Monitor** | Built-in metrics, logs and alerts |

## Creating a VM (portal)
1. **Virtual machines → Create → Azure virtual machine**
2. Pick or create a **resource group**, region, image (Ubuntu) and size
3. Authentication: **SSH public key**; download the private key
4. Inbound ports: **SSH (22)** only
5. Review + create, then copy the **public IP**

## Azure CLI
```bash
az login
az group create --name rg-practice --location centralindia
az vm create --resource-group rg-practice --name vm-practice \
  --image Ubuntu2204 --admin-username azureuser --generate-ssh-keys
az vm list --output table
az vm open-port --resource-group rg-practice --name vm-practice --port 80
az vm deallocate --resource-group rg-practice --name vm-practice   # stop billing for compute
az group delete --name rg-practice                                 # clean up everything
```

## Connecting
```bash
ssh azureuser@<public-ip>
```

## AWS ↔ Azure
| AWS | Azure |
|---|---|
| EC2 | Virtual Machines |
| VPC | Virtual Network (VNet) |
| Security Group | Network Security Group (NSG) |
| S3 | Blob Storage |
| IAM | Entra ID + Azure RBAC |
| CloudWatch | Azure Monitor |
| EKS | AKS |
| Tags / no direct equivalent | Resource Groups |

## Key points
- **Stop vs deallocate:** stopping from inside the OS still bills compute; **deallocate** from the portal or CLI stops it.
- Put each practice setup in its own **resource group** so cleanup is one delete.
- Access is managed with **RBAC roles** (Reader, Contributor, Owner) at subscription, group or resource level.
