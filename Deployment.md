# Deploying the solution
The steps listed here can be followed to set up the solution manually. You can use the convenience scripts which will be faster but less flexible.

## Azure Key Vault

The solution requires one Azure Key Vault. This can be either standard or premium, both are supported

Within the key vault, create a certificate.
- For the subject specify: "CN=something". This can be any value and is irrelevant. 
- Set the desired expiry (for example 3 months) and set up the policy to automatically renew the certificate when close to expiry. 
(Recommended to set a validity of 3 months, and renewal when 30 days remain.)

## Azure Function App
A function app requires a storage account, log analytics and Application Insights, they can all be deployed alongside the Function app, so you do not necessarily have to create these manually.

1. in the Azure portal, create a new Function 
1. select **flex consumption** as the type
1. select the same location as the Azure Key Vault, and select
- runtime stack: .NET
- version: 10 LTS
- instance size: 512MB 
4. for most of the settings defaults will work but,
- enable public access
- do not create a durable task scheduler resource

## Set up App Registration

Create a new app registration, just give it a name and click create (no other settings required at this stage).
After the app registration has been created, do the following:

-  go to **Expose an API**. Click the **Add** button next to "application ID URI. Accept the default value. 
-  go to **app roles**. Create an app role with following settings:
  - display name: Token Request
  - Allowed member types: both
  - value: Token.Request

## Configure Function App

### Setup authentication in Function App

1. Go to the function you previously created, and go to **settings - Authentication**
1. Click on **Add Identity provider**
1. Select **Microsoft**
- select **workforce configuration**
- select **pick an existing app registration in this directory** and select the app registration you previoulsy created. 
- **Allow requests from any application**
- **Allow requests from any identity**
- **use default restrictions based on issuer**

### Grant function access to key vault

1. go to the function you previously created, and go to **settings - identity**
1. enable the system assigned identity. 
1. go to the Azure Key Vault and go to **Access control**
1. click **add - Add Role assignment**
1. select **Key vault crypto user** and assign the function app to this role. Also assigned the function app to the **Key vault certificate user**. 

### Configuration Environment variables

The Function App requires several settings to function. 

Go to **Settings - Environment variables - App Settings**
Add the following settings and set the values: 


| Name | Value |
|---|---|
| CertificateName | set name of the certificate |
| JwtIssuer | set to the address of the function app (this is the value set in the token). ex. https://func-jwtissuer.azurewebsites.net |
| KeyVaultUri | set to the ULR of the keyvault ex. https://keyvault.vault.azure.net |
| TokenLifetimeMinutes | set the expiry of the issued token, in minutes. ex. 15 |
| TokenAudience | specify the token audience to use. This must match the audience in the JWT issued by Entra |
| useJwtSubject | if specified, the subject from the Entra token is used for the new token. true or false |

The TokenAudience and useJwtSubject paramters allow us to lock down some of the values used in the new issued token. If the TokenAudience is specified, the audience put in the initial request is ignored. Instead, the value specified in the parameter, will be used provided it matches the value in the JWT token issued by Entra. The useJwtSubject will use the subject from the Entra token. If both are set, there is no JSON payload required as the values will be ignored. 


## Grant the managed identity access to request a token from the function app. 

Each managed identity needs to be assigned to the app registration with the app role that was previously created. Currently, this cannot be done in UI and must be done using Azure CLI or PowerShell. Below instructions use PowerShell. 

This script requires the **Microsoft.Graph** module to be installed. The user account running this will need application administrator permissions in Entra ID. 

The following must be set: 
- replace "hostname" with the hostname of the server who's managed identity you want to use. 
- replace "app_registration_name" with the name of the app registration you previously created. 
- replace "Token.Request" with the name of the app role you created. If you followed the instructions here, this will already be correct. 

```powershell
connect-MgGraph -scopes "AppRoleAssignment.ReadWrite.All", "Application.Read.All"

# set script variables
$midName = "hostname"  #name of the user managed identity, or the server name for system managed identity
$appReg = "app_registration_name" #name of the FIRST app registration (for the Ansible webhook)
$appRoleName = "Token.Request" 

# get the IDs
$mid = get-MgServicePrincipal -Filter "DisplayName eq '$midName'"
$appRegSp = get-MgServicePrincipal -Filter "DisplayName eq '$appReg'"
$appRole = $appRegSp.AppRoles | Where-Object {$_.Value -eq $appRoleName}

# assign the role
new-mgserviceprincipalAppRoleAssignment `
 -servicePrincipalId $mid.id `
 -principalId $mid.Id  `
 -resourceId $appRegSp.Id `
 -AppRoleId $appRole.Id
```

>Note: managed identities for hosts (whether Azure hosted, or Azure ARC) can be found in Entra ID by going to **Enterprise Applications**, change the filter for **Application Type=Enterprise Application** to **Application Type = managed identities**. This is just for reference, there are no settings that need to be changed here.

## Deploy the function app

You can deploy the function directly from Visual Studio Code. 

1. install the Azure Resources and Azure Functions extensions in Visual Studio Code. Depending on the platform, you also want to ensure you have the dotnet-sdk installed (on MacOs this can be done through HomeBrew).  
1. Connect to Azure. In the Azure section, at the bottom, you will find 'local project' under "workspace". Right click and select **Deploy to Azure**. You'll be requested to select the correct subscription, function app etc. 