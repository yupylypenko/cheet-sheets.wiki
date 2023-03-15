# General information

One of the very important part of utomation is Infrastructure as a Code. 
In this section I will keep main tools and tips of them.  

# Tools 

## Pulumi 
## Terraform
### Terraform in Azure
Azure Terraform extention of VS code  
Install Terrafrom to local Linux  
```
curl -O https://releases.hashicorp.com/terraform/1.1.7/terraform_1.1.7_linux_amd64.zip
unzip terraform_1.1.7_linux_amd64.zip
mv terraform /usr/local/bin/
```
Authenticate Terrafrom to Azure  
Login in bash:
```
az login
export MSYS_NO_PATHCONV=1
az ad sp create-for-rbac --name <SERVICE PRINCIPAL NAME> --role Contributor
```

Login in PowerShell:
```
Connect-AzAccount
Get-AzContext
SetAzContext -Subscription "<subscription>"
$sp = New-AzADServicePrincipal -DisplayName <service principal name> -Role 'Contributor'
#Display principal
$sp.AppId
#Get password
$sp.PasswordCredentials.SecretText

```

To check list of account:  
```
az account list --query "[?user.name=='<email>'].{Name:name, ID:id, Default:isDefault}" --output table
az account set --subscription "<subscription>"
```  

Importing existing resources  
```
terraform init
resource "azurerm_resource_group" "rg" {}
az group list
terraform import azurerm_resource_group.rg <subscription>
terraform state list
```  

Validate  
```
terraform fmt
terreform validate
```  

Store Terraform State in Azure  
Add backend storage account and container to .tf file  
Azure Storage blobs are automatically locked and visible on Azure portal.  
It is encrypted at rest.  

```
echo "$(terraform output kube_config)" > ./azurek8s
#Delete EOT in file
export KUBECONFIG=./azurek8s
kubectl get nodes
```





## Terragrunt

Dry Terraform code
Dry Teraform state

# For DBs
