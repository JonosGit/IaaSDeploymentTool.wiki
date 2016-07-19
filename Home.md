Welcome to the IaaSDeploymentTool wiki!

Script Functional Summary

* Automated creation of Resource Groups if they do not exist
* Creation of Storage configuration required for deployment
* Automated deployment of Resource Group > VNET > SubNet configuration.
* Automated deployment of Network Security Group
* Dual NIC/Single NIC configuration

To create a new VM,
-VMName = “NewVM”

To Specify a new resource group, or update an existing one for the VM that has been defined 
-ResourceGroupName = “RG”

To create or update a VNET,
-NewVnet = “True”

To specify the name of the VNET, 
-VNetName = “VNET”

To Specify a new resource group, or update an existing one for the VNET that has been defined 
-vNetResourceGroupName = “RGVNET”

To deploy a Network Security Group
-NSGEnabled True

** -NSGName is required when using this option.

To deploy or update an Availability Set,
-AvailabilitySet <True>

** Specify Availability Set Name when using this setting.

Note: Availability sets are deployed with 3 fault domains, by default.

To specify the destination subnet,

-depsub1 <Subnet ID>

-depsub2 <Subnet ID>

0 – 10.120.0.0/24

1 - 10.120.1.0/24

2 - 10.120.2.0/24

3 - 10.120.3.0/24

4 - 10.120.4.0/24

5 - 10.120.5.0/24

6 - 10.120.6.0/24

7 - 10.120.7.0/24

	Note: -depsub2 is only used on servers with two NICS, PFSense, Free BSD and Checkpoint. It configures the secondary network subnet.

To use Network Configuration Switch, 

-ConfigIps  <Configuration>
UsePublicPvtIP – Deploys the server with a Public IP and the private IP specified by the user.

	** -PvtIPNic1 is required when using this option.

** Note the subnet in use for the Network Interfaces private ip address and ensure it is in the correct subnet. The subnet can be defined by passing -depsub1.

DynPvtNoPublic - Deploys the server without Public IP using automatically generated private IP.

Managed – Deploys the default configuration of a Public IP and automatically generated private IP.

NoPublicStatPvtIP – Deploys the server without a Public IP using the private IP specified by the user.

	** -PvtIPNic1 is required when using this option.

** Note the subnet in use for the Network Interfaces private ip address and ensure it is in the correct subnet. The subnet can be defined by passing -depsub1.

To select a specific Image Type for deployment, 

-VMMarketImage <Image ShortName>

	Redhat 6.7 – Red67

	Redhat7.2 – Red72

	Windows 2012 R2 – w2k12

	PFSense 2.5 – pfsense

	Free BSD – free

	Suse – suse

	CentOs 7.2 – cent

	Ubuntu 14.04 – ubun

	SQL Server 2016 (on Windows 2012 host) – sql

	MySql – mysql

	CheckPoint – check

	Windows 2008 R2 – w2k8

	Windows 2016 – w2k16


To deploy a VM Extension, 

-AzExtConfig <Extension Type>

ExtVMAccess – Adds Azure Access Extension – Added by default during VM creation

ExtMSAV – Adds Azure Antivirus Extension

ExtCustScript – Adds Custom Script for Execution (Requires Table Storage Configuration first)

ExtAzureDiag – Adds Azure Diagnostics Extension

ExtAzureAddDom – Adds Azure Domain Join Extension

ExtAzureChef – Adds Azure Chef Extension (Requires Chef Certificate and Settings info first)

WinBootChef – Calls Knife command to install Chef Agent on Server

LinuxBootChef – Calls Knife command to install Chef Agent on Server

