# Azure CLI -- Overview and Usage

## 1. What is Azure CLI?

Azure CLI is a command-line utility developed by Microsoft for working
with Microsoft Azure. It lets users interact with Azure services by
entering commands in a terminal, rather than completing every task
through the Azure Portal.

With Azure CLI, we can provision, configure, monitor, and remove cloud
resources from the command line.

## 2. Why is Azure CLI Used?

Azure CLI is useful for several cloud administration and DevOps
activities:

-   **Resource creation:** Provision resources such as virtual machines,
    storage accounts, and resource groups.
-   **Resource management:** View, modify, and configure resources that
    already exist.
-   **Resource removal:** Delete resources that are no longer required.
-   **Task automation:** Run repeated administration tasks through
    scripts.
-   **Faster operations:** Carry out tasks with commands instead of
    navigating through multiple portal pages.
-   **DevOps workflows:** Include Azure commands in automation scripts
    and CI/CD pipelines.

## 3. Where Can We Run Azure CLI?

Azure CLI can be used in different command-line environments, including:

-   Windows Command Prompt (CMD)
-   Windows PowerShell
-   Visual Studio Code integrated terminal
-   Azure Cloud Shell
-   Linux terminal
-   macOS terminal

## 4. Common Azure CLI Commands

  -----------------------------------------------------------------------
  Command                             Description
  ----------------------------------- -----------------------------------
  `az login`                          Sign in to an Azure account.

  `az logout`                         Sign out of the current Azure
                                      session.

  `az account list`                   Display the subscriptions available
                                      to the signed-in account.

  `az account show`                   Show details of the currently
                                      selected subscription.

  `az group list`                     Display the resource groups in the
                                      selected subscription.

  `az group create`                   Create a new resource group.

  `az group show`                     View information about a particular
                                      resource group.

  `az group update`                   Change supported properties of a
                                      resource group.

  `az group delete`                   Remove a resource group and its
                                      resources.
  -----------------------------------------------------------------------

> **Note:** Be careful when using `az group delete`. Deleting a resource
> group can also delete the resources inside it.

## 5. Basic Working Flow of Azure CLI

Azure CLI works as a link between the user and Azure services:

1.  **User:** Enters a command in a supported terminal.
2.  **Azure CLI:** Reads the command and sends the requested operation
    to Azure.
3.  **Azure platform:** Processes the request and performs the
    operation, if it is authorized and valid.
4.  **Result:** The terminal displays the command output, such as a
    success response or an error message.

### Simple Flow Diagram

``` text
User enters a command
        |
        v
     Azure CLI
        |
        v
 Azure Cloud Services
        |
        v
Output: Success or Error
```

## 6. Summary

Azure CLI is a command-line tool used to control and manage Microsoft
Azure resources. It helps cloud administrators and DevOps engineers
perform resource operations, automate routine work, and integrate Azure
tasks into deployment pipelines.
