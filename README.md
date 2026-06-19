# ShadowDrop - Secure Mission File Sharing System

ShadowDrop is a secure cloud-based file sharing system built on Microsoft Azure. It provides temporary and controlled access to sensitive files using Azure Blob Storage and Shared Access Signatures (SAS) while implementing layered security through Azure Entra ID, RBAC, Virtual Networks, Network Security Groups, and Virtual Machines.

## Features

- Secure file storage using Azure Blob Storage
- Temporary file sharing with Shared Access Signatures (SAS)
- Role-Based Access Control (RBAC)
- User and Group management with Azure Entra ID
- Network isolation using Azure Virtual Network
- Firewall rules with Network Security Groups (NSG)
- Secure administrative access through RDP
- Storage account restricted to trusted network paths
- Layered security architecture

## Architecture

```
Users (Agents / Directors)
          ↓
Azure Entra ID
          ↓
RBAC Authorization
          ↓
Mission Control VM
(RDP Access + NSG)
          ↓
Virtual Network
          ↓
Azure Storage Account
(GZRS + Hot Tier)
          ↓
Blob Container
(Classified Files)
          ↓
Shared Access Signature (SAS)
```

## Azure Services Used

- Azure Entra ID
- Azure Virtual Machine
- Azure Blob Storage
- Azure Storage Account
- Shared Access Signature (SAS)
- Azure Virtual Network
- Network Security Group (NSG)
- Resource Group
- Azure RBAC

## Security Implementation

- Storage account accessible only through trusted networks.
- Administrative access restricted through RDP.
- Role-based access implemented using Azure RBAC.
- Temporary file access provided through SAS tokens.
- Multiple layers of network and identity security.

## Project Flow

1. User authentication through Azure Entra ID.
2. Authorization using RBAC.
3. Secure access through trusted VM and VNet.
4. Files stored in Azure Blob Storage.
5. Temporary access generated using SAS tokens.
6. Expired tokens automatically revoke access.

## Future Enhancements

- Web interface for file upload and sharing.
- Automatic SAS token generation.
- Activity logging and monitoring.
- Multi-level clearance roles.
- Azure Key Vault integration.

## Author

Arsh Dhillon