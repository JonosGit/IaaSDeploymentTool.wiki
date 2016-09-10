This guide is intended to get you up and running with the iaas_deployment_tool.ps1 script in a little under 5 minutes. Let’s get through the painful stuff first.

1.	The script requires Azure PowerShell version 2.0 or newer in order to run. If the script is executed with an older version of PowerShell you will see an error indicating the version is not correct. Please update to 2.x or newer and re-run the script if this occurs.

2.	Within the script there is a function called ‘VerifyProfile’ which contains a parameter for a file path and json file.  $ProfileFile = "C:\temp\profile.json" . If you are leveraging a json file for authentication “Select-AzureRmProfile -Path $ProfileFile” currently for other scripts you can use the same json here to automate the login of your account to azure when the script is run. If you haven’t yet used this capability login to Azure using ‘Add-AzureRmAccount’ and execute the command save-azurermprofile -Path (Local path on your workstation). Update the parameter above with the filename and path you saved the json to and you will be able to login using the saved profile json. Otherwise you will be prompted for your credentials at run-time.

3.	Note that a .log file will be created in the directory the script is executed in.

Command Syntax and Structure

Core parameters that are required to execute the script

Summary: VMName and the other parameters below are required at runtime. Depending on which values are passed with regards to ConfigIPs, additional information may be required. This configuration expects an existing VNET, if one does not exist with the name passed it will create it. If you are just getting started you could try out creating a windows 2012 r2 server with a single NIC on a new VNET by passing

-VM ‘win001’ -Image ‘w2k12’ -Rg ‘ResGroup’ -vnetrg ‘ResGroup’ -vnet ‘myvnet’ -ConfigIPs ‘Single’

Options that are available for Network Configuration using -ConfigIps

PvtSingleStat & PvtDualStat – Deploys the server with a Public IP and the private IP(s) specified by the user. 
SubnetID and NicIp  are required parameters in this scenario.

-sub1 ‘5’ -ConfigIPs ‘PvtSingleStat’ -nic1 10.120.4.169 

NoPubSingle & NoPubDual - Deploys the server without Public IP using automatically generated private IP(s).
SubnetIDs  are required parameters in this scenario.

-sub1 ‘4’ -sub2 ‘5’ -ConfigIPs ‘NoPubDual’

Single & Dual – Deploys the default configuration of a Public IP and automatically generated private IP(s).
 SubnetIDs  are suggested parameters in this scenario.

-sub1 ‘6’ -sub2 ‘7’ -configip ‘dual’

StatPvtNoPubDual & StatPvtNoPubSingle – Deploys the server without a Public IP using the private IP(s) specified by the user. SubnetID and NicIp  are required parameters in this scenario.

-sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.9 -Nic2 10.120.2.7

Optional Commands to pass at runtime

-AddVnet $True/$False – Creates a new VNET with the VNETName specified.

-AddVNet $True -VNETName ‘vnet’

-NSGEnabled $True/$False – Creates an NSG if one does not exist, updates existing NSG, adds new VM interfaces to existing NSG

-NSGEnabled $True -NSGName ‘NSG’ 

-AddAvailabilitySet $True/$False – Creates a new availability set with an auto generated name if -AvailabilitySetName is not passed. Updates an existing availability set if one already exists and the -AvailabilitySetName is passed.
-AddAvailabilitySet $True -AvailabilitySetName ‘myavailabilityset’

-AddFQDN $True/$False – Creates a fully qualified domain name for the Public IP Address of the new VM based on the -DNLabel. For example:

-sub1 4 -ConfigIPs Single -AddFQDN $True -fqdn myssda1

-AzExtConfig ‘ExtensionName’ – Deploys the Azure Extension Specified after the VM has been deployed. Can be used to deploy custom scripts, chef agent, puppet agents, azure diagnostics, OMS agent and DSC.

-AzExtConfig diag

Note that some extensions require additional information to passed in order to complete successfully.

Examples Index

Firewall/Proxy Images – Dual Homed

.\azdeploy.ps1 -VM pfsense -Image pfsense -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.9 -Nic2 10.120.2.7

.\azdeploy.ps1 -vm check01 -image check -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 6 -sub2 7 -configip dual -avset $true

.\azdeploy.ps1 -VM barr001 -Image barrahourngfw -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.11 -Nic2 10.120.2.11

.\azdeploy.ps1 -VM barr002 -Image barrahourspam -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.12 -Nic2 10.120.2.12

.\azdeploy.ps1 -VM f5app01 -Image f5appfire -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.13 -Nic2 10.120.2.13

.\azdeploy.ps1 -VM f5lb01 -Image f5bigip -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.16 -Nic2 10.120.2.16
