Welcome to the IaaSDeploymentTools wiki!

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
* 15 Market Images including RedHat, Windows 2012 R2, Ubuntu, Pfsense and more
* Accepts CSV for batch operations