# Azure Data Access Chain Analysis and Exposure Assessment

## Executive Summary

This investigation traced an application's complete data-access chain within an Azure environment. The assessment examined the storage platform, authentication model, network access path, and secret management workflow used by the application.

The primary storage account was configured according to Azure security best practices through identity-based authentication, private networking, and centralized secret management. However, a second storage account within the same resource group exposed a copy of the same data through anonymous public access, effectively bypassing all protections applied to the primary platform.

This assessment demonstrates that data security depends on protecting every location where data resides, not merely the intended production resource.

---

# Environment Overview

The investigation was performed within the resource group **rg-madhat-lab-chap6**, which contained the primary storage account, private networking resources, managed identities, and Azure Key Vault resources.

## Figure 1. Resource Group Inventory

![Resource Group Inventory](images/lab6/stop_5.png)

*Figure 1. Resource inventory within the resource group.*

---

# 1. The Data

The application stores customer information within an Azure Storage Account. The storage account exposes a Blob service endpoint, which serves as the hostname referenced by connection strings, DNS records, network traffic, and application configuration.

The endpoint hostname represents the beginning of the application's data-access path and provides the destination that later resolves through Azure Private Link.

## Figure 2. Storage Account Endpoint Configuration

![Storage Account Endpoint](images/lab6/stop_1.png)

*Figure 2. Storage account service endpoints.*

### Key Finding

The storage account hostname serves as the primary destination referenced throughout the authentication and networking workflow.

---

# 2. The Key Posture

The storage account configuration was reviewed to determine whether access could be obtained through storage account keys or required Microsoft Entra authentication.

The setting **Allow storage account key access** was configured as **Disabled**, preventing users or applications from bypassing Microsoft Entra authentication through account keys.

## Figure 3. Storage Account Configuration

![Storage Account Configuration](images/lab6/stop_2.png)

*Figure 3. Storage account configuration showing key-based access disabled.*

Access Control (IAM) permissions were reviewed to identify which application identity possessed access to the storage account.

## Figure 4. IAM Access Review

![IAM Review](images/lab6/stop_2.1.png)

*Figure 4. Check Access workflow used to identify assigned identities.*

Review of role assignments identified the managed identity **id-lab-app-chap6** as the application identity. The identity possessed the **Storage Blob Data Contributor** role.

## Figure 5. Managed Identity Role Assignment

![Managed Identity Assignment](images/lab6/stop_2.2.png)

*Figure 5. Managed identity role assignment on the storage account.*

### Key Finding

Application access was provided through Azure Managed Identity and RBAC rather than shared credentials or storage account keys.

---

# 3. The Network

Storage account networking controls were reviewed to determine how the application reaches storage resources.

Public network access was disabled for the primary storage account.

## Figure 6. Storage Network Configuration

![Storage Networking](images/lab6/stop_3.png)

*Figure 6. Public network access disabled.*

An approved Azure Private Endpoint was configured for the storage account.

## Figure 7. Private Endpoint Configuration

![Private Endpoint](images/lab6/stop_3.1.png)

*Figure 7. Approved private endpoint associated with the storage account.*

The DNS configuration for the private endpoint resolves the storage account hostname to a private IP address within the virtual network.

## Figure 8. Private Endpoint DNS Resolution

![Private Endpoint DNS](images/lab6/stop_3.2.png)

*Figure 8. DNS resolution through Azure Private Link.*

### Key Finding

The application accesses storage through Azure Private Link rather than directly through the public internet.

---

# 4. The Secret

The application's connection information is stored within Azure Key Vault instead of application code or configuration files.

Review of Key Vault identified a secret named **app-db-connection**.

## Figure 9. Key Vault Secrets

![Key Vault Secrets](images/lab6/stop_4.png)

*Figure 9. Key Vault secret inventory.*

The secret was accessible through the Key Vault data plane using the assigned Key Vault Secrets User permissions.

## Figure 10. Secret Version Details

![Secret Details](images/lab6/stop_4.2.png)

*Figure 10. Secret version information.*

### Key Finding

The application retrieves connection information from Azure Key Vault at runtime rather than storing credentials directly within source code or configuration files.

---

# 5. The Second Copy

While the primary storage account implemented multiple security controls, a review of the resource group identified a second storage account named **stmadhatlabbackup**.

## Figure 11. Resource Inventory Identifying the Backup Storage Account

![Resource Inventory](images/lab6/stop_5.png)

*Figure 11. Secondary storage account discovered during resource inventory review.*

Unlike the primary storage account, this account allowed public access.

## Figure 12. Public Network Access Enabled

![Public Access Enabled](images/lab6/stop_5.1.png)

*Figure 12. Public network access enabled for the backup storage account.*

Additionally, anonymous blob access was enabled.

## Figure 13. Anonymous Blob Access Configuration

![Anonymous Blob Access](images/lab6/stop_5.2.png)

*Figure 13. Anonymous blob access enabled.*

Anonymous users could enumerate container contents without authentication.

## Figure 14. Public Container Enumeration

![Container Enumeration](images/lab6/stop_5.3.png)

*Figure 14. Public enumeration of storage container contents.*

The exposed container contained a backup export that could be accessed without authentication.

## Figure 15. Publicly Accessible Backup Export

![Backup Export](images/lab6/stop_5.4.png)

*Figure 15. Publicly accessible backup file.*

### Key Finding

The presence of a publicly accessible backup storage account effectively bypassed all protections implemented on the primary storage account. An attacker would not need to attack the hardened environment because the same data was available through an exposed storage account.

---

# Conclusion

This investigation demonstrated a complete Azure data-access chain involving Microsoft Entra authentication, Managed Identities, RBAC authorization, Azure Private Link networking, and Azure Key Vault secret management.

These controls were correctly implemented on the primary storage platform.

However, the environment remained vulnerable because a second storage account contained the same data while permitting anonymous public access. The assessment demonstrates a core cloud-security principle:

- Security is not a property of a single resource. Security is a property of every location where the data exists.

An attacker does not need to defeat the hardened path when an exposed copy of the same data is available elsewhere.

---

# Resume Line

> Traced a complete Azure data-access chain across Storage Accounts, Private Endpoints, Managed Identities, RBAC, and Key Vault; verified identity-only access and private-network connectivity, then identified a separate storage account exposing backup data through anonymous public access and recommended remediation.
