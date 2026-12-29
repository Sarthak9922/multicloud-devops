* RBAC – Export All Roles from Azure Subscription *

1. What is RBAC?
Ans-> RBAC (Role-Based Access Control) is an authorization system used to manage who can access Azure resources and what actions they can perform.

2. Practical Task: Export All Azure Roles
Steps:
    1. Login to the Microsoft Azure Portal.
    2. Search for Subscriptions.
    3. Select your Azure Subscription.
    4. Go to Access Control (IAM).
    5. Open the Roles tab.
    6. Explore all available roles.
    7. Review role names, descriptions and permissions.
    8. Export all roles using Azure PowerShell or Azure CLI.

  3. Azure Built-in Roles
    Role	                                         Permission
Owner                            	          Full access + assign roles
Contributor	                                Manage resources but cannot assign roles
Reader	                                    View resources only
User Access Administrator	                  Manage user access
Storage Blob Data Reader	                  Read blob data
Virtual Machine Contributor	                Manage virtual machines
