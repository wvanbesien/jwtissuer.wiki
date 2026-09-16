The solution can be deployed using the CLI and Bicep. Clone the repository the follow the instrutions below. 

## Prerequisites

| Tool | Minimum version | Install |
|------|----------------|---------|
| Azure CLI | 2.61+ | https://learn.microsoft.com/cli/azure/install-azure-cli |
| Bicep CLI | auto-installed by `az bicep upgrade` | `az bicep upgrade` |
| .NET SDK | 10.0 | https://dotnet.microsoft.com/download |
| PowerShell | 7+ (or Windows PowerShell 5.1) | https://github.com/PowerShell/PowerShell |

---

# Deployment using bicep and Azure CLI. 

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

---

## Deployment Steps

### 1. Sign in to Azure

```powershell
az login
az account set --subscription <subscription-id>
```

### 2. Create the Resource Group

```powershell
az group create --name ae-jwtissuer-rg --location australiaeast
```

### 3. Create the Entra ID App Registration

This registration is used by Easy Auth to validate bearer tokens presented to `/token`.

```powershell
# Create the app registration
$app = az ad app create `
  --display-name "jwt-issuer-auth" `
  --sign-in-audience "AzureADMyOrg" `
  | ConvertFrom-Json

$appId   = $app.appId
$tenantId = (az account show --query tenantId -o tsv)

Write-Host "App ID (aadClientId):  $appId"
Write-Host "Tenant ID (aadTenantId): $tenantId"

# Create the Enterprise Application (service principal) for role assignments
az ad sp create --id $appId
```

#### Add an App Role for callers

Callers must hold the `Token.Request` app role on this registration.

```powershell
$roleId = [System.Guid]::NewGuid().ToString()

$appRoles = @(
  @{
    id               = $roleId
    displayName      = "Token Request"
    description      = "Allows a service principal to request JWT tokens"
    value            = "Token.Request"
    allowedMemberTypes = @("Application")
    isEnabled        = $true
  }
) | ConvertTo-Json -Depth 5 -Compress

az ad app update --id $appId --app-roles $appRoles
```

### 4. Update `infra/main.bicepparam`

Open `infra/main.bicepparam` and set:

```
param aadTenantId = '<tenantId from step 3>'
param aadClientId = '<appId from step 3>'
param baseName    = '<short unique name, e.g. jwtissuer-dev>'
param location    = '<azure region, e.g. australiaeast>'
```

### 5. Deploy Infrastructure

```powershell
az deployment group create `
  --resource-group ae-jwtissuer-rg `
  --template-file infra/main.bicep `
  --parameters infra/main.bicepparam `
  --output table
```

The deployment creates:
- Azure Key Vault (RBAC-enabled, standard tier)
- Storage Account (Standard LRS, used by the Flex Consumption runtime)
- Flex Consumption hosting plan (Linux, FC1)
- Function App with System-Assigned Managed Identity and Easy Auth configured
- RBAC role assignments for the Function App's identity on Key Vault and Storage

> **Note:** The Key Vault certificate is **not** created by Bicep (ARM cannot
> reliably provision data-plane Key Vault resources when RBAC is enabled).
> Create it in the next step.

### 6. Create the Signing Certificate

Grant yourself the Key Vault Certificates Officer role, then create the certificate.

```powershell
$kvName = "kv-jwtissuer-dev"   # kv-<baseName>
$kvId   = (az keyvault show --name $kvName --resource-group ae-jwtissuer-rg --query id -o tsv)
$myId   = (az ad signed-in-user show --query id -o tsv)

az role assignment create `
  --role "Key Vault Certificates Officer" `
  --assignee $myId `
  --scope $kvId

# Role propagation can take up to 5 minutes — wait before continuing
Start-Sleep -Seconds 60

$certPolicy = @{
  keyProperties = @{
    keyType    = "RSA"
    keySize    = 2048
    reuseKey   = $false
    exportable = $false        # private key cannot be exported (HSM-compatible)
  }
  secretProperties = @{ contentType = "application/x-pkcs12" }
  x509CertificateProperties = @{
    subject          = "CN=jwt-signing-cert"
    validityInMonths = 12
  }
  lifetimeActions = @(
    @{
      action  = @{ actionType = "AutoRenew" }
      trigger = @{ daysBeforeExpiry = 30 }
    }
  )
  issuerParameters = @{ name = "Self" }
} | ConvertTo-Json -Depth 10 -Compress

az keyvault certificate create `
  --vault-name $kvName `
  --name jwt-signing-cert `
  --policy $certPolicy
```

### 7. Build and Deploy the Function Code

```powershell
cd src\JwtIssuer
dotnet publish -c Release -o publish

cd publish
Compress-Archive -Path * -DestinationPath ..\function.zip -Force
cd ..

az functionapp deployment source config-zip `
  --resource-group ae-jwtissuer-rg `
  --name func-jwtissuer-dev `
  --src function.zip
```

### 8. Grant Callers the App Role

For each Managed Identity that needs to call `/token`, assign the `Token.Request`
app role.

```powershell
# Object ID of the jwt-issuer-auth enterprise application
$resourceSpId = (az ad sp show --id $appId --query id -o tsv)

# App Role ID
$appRoleId = (az ad app show --id $appId `
  --query "appRoles[?value=='Token.Request'].id" -o tsv)

# Object ID of the calling Managed Identity's service principal
$callerObjectId = "<object-id-of-caller-managed-identity>"

az rest --method POST `
  --url "https://graph.microsoft.com/v1.0/servicePrincipals/$resourceSpId/appRoleAssignedTo" `
  --body "{`"principalId`": `"$callerObjectId`", `"resourceId`": `"$resourceSpId`", `"appRoleId`": `"$appRoleId`"}"
```