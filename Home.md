Welcome to the IaaSDeploymentTools wiki!

Why did I create these tools?
Azure is an amazing platform that is still in its infancy and thus still a bit quirky in the way some of the operations are executed via Azure PowerShell regardless of whether ARM json templates or just PowerShell are used for automation. Specifically, the image creation steps are not necessarily standardized. These scripts account for some of those differences for both ARM Json based deployments as well as for ARM PowerShell deployments.
There are also a number of Azure operations which can currently only be executed when a VM is created. Some of these operations include adding a VM to an availability set and provisioning network adapters. Provisioning VMs will also always require a Network to place the VM on, as well as Blob storage to place the VHD in, and a Resource Group for all of the items created for the VM. By combining all the steps into a single consolidated script it vastly simplifies the creation process. The end result of the script (which in the longer term will be converted to a module) is to provide a flexible automation deployment tool which can be used for either ad-hoc deployments or as part of a release process into Azure. 

This site provides a set of tools that can be used to manage and deploy Azure ARM IaaS v2 Market Images with a simple set of commands.

Scripts Functional Summary

IaasDSCTool - Powershell Azure DSC deployment tool
* Automated creation of Resource Groups if they do not exist
* Creation of Storage configuration required for deployment
* Provides 6 frequently used DSC Configurations

IaasExtensionTool - Powershell Azure Extensions deployment tool
* Automated creation of Resource Groups if they do not exist
* Creation of Storage configuration required for deployment
* Supports numerous extensions for Azure VM ARM deployment

IaaSDeploymentTool - Powershell Provisioning Automation Script - Currently Rev 2.3
* Automated creation of Resource Groups if they do not exist
* Creation of Storage configuration required for deployment
* Automated deployment of Resource Group > VNET > SubNet configuration.
* Automated deployment of Network Security Group
* Dual NIC/Single NIC configuration
* 24 Market Images including RedHat, Windows 2012 R2, Ubuntu, Pfsense and more
* Accepts CSV for batch operations