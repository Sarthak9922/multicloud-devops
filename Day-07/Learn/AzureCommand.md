Task	  			                Command
Check CLI version	          az --version
Upgrade CLI	                az upgrade
Login	                      az login
Show account	              az account show
List subscriptions	        az account list --output table
Select subscription	       "az account set --subscription ""ID"""
Logout	                    az logout
Clear account cache	        az account clear
List groups	                az group list --output table
Show group	                az group show --name Sarthak-rg
Check group existence	      az group exists --name Sarthak-rg
Create group	              az group create --name Sarthak-rg --location   centralindia
Delete group	              az group delete --name Sarthak-rg --yes
Update tags	               az group update --name Sarthak-rg --set tags.Owner=Sahil tags.Environment=DEV
List locks	               az lock list --resource-group Sarthak-rg --output table
Create lock	               az lock create --name Sarthak-Lock --lock-type CanNotDelete --resource-group Sarthak-rg
Delete lock	               az lock delete --name Sarthak-Lock --resource-group Sarthak-rg
Run script	               .\Day-07\Labs\create-multiple-rg.ps1
