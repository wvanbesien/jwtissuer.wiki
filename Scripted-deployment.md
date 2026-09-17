The solution can be deployed using the CLI and Bicep. Clone the repository the follow the instrutions below. 

# Prerequisites

| Tool | Minimum version | Install |
|------|----------------|---------|
| Azure CLI | 2.61+ | https://learn.microsoft.com/cli/azure/install-azure-cli |
| Bicep CLI | auto-installed by `az bicep upgrade` | `az bicep upgrade` |
| .NET SDK | 10.0 | https://dotnet.microsoft.com/download |
| PowerShell | 7+ (or Windows PowerShell 5.1) | https://github.com/PowerShell/PowerShell |

---

## Required Permissions

### Azure RBAC

You need **Owner** on the target resource group (or subscription).
`Contributor` alone is not enough because the Bicep template creates role
assignments (Key Vault and Storage RBAC).

```powershell
# Verify your current roles on the resource group
az role assignment list `
  --resource-group <resource-group> `
  --assignee (az ad signed-in-user show --query id -o tsv) `
  --output table
```

### Entra ID

| Action | Required role |
|--------|--------------|
| Create an App Registration | **Application Developer** or **Application Administrator** |
| Add App Roles to the registration | Owner of the application **or** Application Administrator |
| Create the Enterprise Application (service principal) | Same as above |
| Assign an App Role to a Managed Identity | **Application Administrator** or **Cloud Application Administrator** (or owner of the enterprise application) |

> If your tenant requires admin consent for app role assignments you will also need
> a **Privileged Role Administrator** or **Global Administrator** to grant consent.

# Deployment using bicep and Azure CLI. 

Clone the whole repository to a local path. 

## 1. Set parameters
Edit the main.bicepparam file with appropriate settings for your environment. 

## 2. Login to Azure

Login to azure:
```
az login
```
Ensure the correct subscription is selected. 

Otherwise, select the subscription with:
```powershell
az account set --subscription <subscription-id>
```

## 3. run the deployment script. 

```powershell
./deploy.ps1 -resourceGroup "<resourcegroupname>" -Location "<azurelocation>" -Basename "jwtissuer-dev"

The script may prompt for some additional values. 


