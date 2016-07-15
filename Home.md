Welcome to the IaaSDeploymentTool wiki!

Script Functional Summary
Automated creation of Resource Groups if they do not exist
Creation of Storage configuration required for deployment
Automated deployment of Resource Group > VNET > SubNet configuration.
Automated deployment of Network Security Group
Dual NIC/Single NIC configuration 
Automated Post Installation Deployment of Azure Extensions
	CustomScript Extension
	Azure Diagnostic Extension
	VMAgent Extension
	Symantec AV Extension
Script Configuration Overview
Core Parameters
 $vmMarketImage = "w2k16",
 $NewVnet = "False",
 $VMName =  “serv0001”,
 $ResourceGroupName = "AIP",
 $VMSize = "Standard_A3",
 $locadmin = 'localadmin'
 $locpassword = 'PassW0rd!@1',
 $Location = "WestUs",
 $SubscriptionID = '',
 $TenantID = '',
 $StorageName = $VMName + "str",
 $StorageType = "Standard_GRS",
 $InterfaceName1 = $VMName + "nic1",
 $InterfaceName2 = $VMName + "nic2",	The image type to deploy
Create or Update an existing VNET
The Name of the VM to Deploy
The Name of the Resource Group to deploy the VM in.
The Size to use when provisioning the new VM.
The name of the local administrator account to create.
The password to use for the local administrator.
The regional location to deploy to in Azure
The Subscription ID to reference when logging in.
The Tenant ID to reference when logging in.
Name of Storage account created for deployment.
Type of Storage to use for the deployment.
Name of the Primary NIC
Name of the Secondary
Network Parameters
 $vNetResourceGroupName = "AIP",
 $VNetName = "AIPNET",
 $DepSub1 = 5,
 $DepSub2 = 2,
 $NoPublicIP = "False"
 $NSGName = "AIPNS",
 $NSGEnabled = "False",	The Resource Group the VNET exists in or should be created in.
The new or existing VNET to use for the deployment
The Subnet ID to deploy the NIC1 interface onto
The Subnet ID to deploy the NIC2 interface onto
Disables Public IP Creation
The name of the new or existing NSG to use for the deployment.
Deploy or update an existing NSG

Script Component Information
Logging into Azure
	Add-AzureRmAccount -TenantId $TenantID -SubscriptionId $SubscriptionID
 
try {
Get-AzureRmResourceGroup -Location $Location -ErrorAction Stop
}
catch {
    Write-Host -foregroundcolor Yellow `
    "User has not authenticated, use Add-AzureRmAccount or $($_.Exception.Message)"; `
    continue 
}
Finally { }
Creating the VM Resource Group	New-AzureRmResourceGroup -Name $ResourceGroupName -Location $Location -force | ft ResourceGroupName

Creating the VNET Resource Group	New-AzureRmResourceGroup -Name $vNetResourceGroupName -Location $Location -force | ft ResourceGroupName
Creating the VNET	$subnet1 = New-AzureRmVirtualNetworkSubnetConfig -AddressPrefix 10.51.0.0/24 -Name perimeter
$subnet2 = New-AzureRmVirtualNetworkSubnetConfig -AddressPrefix 10.51.1.0/24 -Name web
$subnet3 = New-AzureRmVirtualNetworkSubnetConfig -AddressPrefix 10.51.2.0/24 -Name intake
$subnet4 = New-AzureRmVirtualNetworkSubnetConfig -AddressPrefix 10.51.3.0/24 -Name data
$subnet5 = New-AzureRmVirtualNetworkSubnetConfig -AddressPrefix 10.51.4.0/24 -Name monitoring
$subnet6 = New-AzureRmVirtualNetworkSubnetConfig -AddressPrefix 10.51.5.0/24 -Name analytics
$subnet7 = New-AzureRmVirtualNetworkSubnetConfig -AddressPrefix 10.51.6.0/24 -Name backup
$subnet8 = New-AzureRmVirtualNetworkSubnetConfig -AddressPrefix 10.51.7.0/24 -Name management
New-AzureRmVirtualNetwork -Location WestUS -Name $VNetName -ResourceGroupName $vNetResourceGroupName -AddressPrefix '10.51.0.0/21' -Subnet $subnet1,$subnet2,$subnet3,$subnet4,$subnet5,$subnet6,$subnet7,$subnet8 -Force;
Get-AzureRmVirtualNetwork -Name $VNetName -ResourceGroupName $vNetResourceGroupName | Get-AzureRmVirtualNetworkSubnetConfig | ft "Name"

Creating the NSG	Write-Host "Network Security Group Preparation in Process"
$httprule = New-AzureRmNetworkSecurityRuleConfig -Name "FrontEnd_HTTP" -Description "HTTP Exception for Web frontends" -Protocol Tcp -SourcePortRange "80" -DestinationPortRange "80" -SourceAddressPrefix "*" -DestinationAddressPrefix "10.51.0.0/21" -Access Allow -Direction Inbound -Priority 200
$httpsrule = New-AzureRmNetworkSecurityRuleConfig -Name "FrontEnd_HTTPS" -Description "HTTPS Exception for Web frontends" -Protocol Tcp -SourcePortRange "443" -DestinationPortRange "443" -SourceAddressPrefix "*" -DestinationAddressPrefix "10.51.0.0/21" -Access Allow -Direction Inbound -Priority 201
$sshrule = New-AzureRmNetworkSecurityRuleConfig -Name "FrontEnd_SSH" -Description "SSH Exception for Web frontends" -Protocol Tcp -SourcePortRange "22" -DestinationPortRange "22" -SourceAddressPrefix "*" -DestinationAddressPrefix "10.51.0.0/21" -Access Allow -Direction Inbound ` -Priority 203
$nsg = New-AzureRmNetworkSecurityGroup -ResourceGroupName $vNetResourceGroupName -Location "West US" -Name $NSGName -SecurityRules $httprule,$httpsrule, $sshrule
Get-AzureRmNetworkSecurityGroup -Name $NSGName -ResourceGroupName $vNetResourceGroupName
Creating the Storage Account	$StorageAccount = New-AzureRmStorageAccount -ResourceGroupName $ResourceGroupName -Name $StorageName.ToLower() -Type $StorageType -Location $Location
Get-AzureRmStorageAccount -Name $StorageName -ResourceGroupName $ResourceGroupName | ft "StorageAccountName"

Determine Market Place Image to use	switch -Wildcard ($vmMarketImage)
	{
		"*pf*" {
Write-Host "PfSense VM Image Preparation in Process"
If ($NoPublicIP -eq "False")
{
$PIp = New-AzureRmPublicIpAddress -Name $InterfaceName1 -ResourceGroupName $ResourceGroupName -Location $Location -AllocationMethod "Dynamic"
$VNet = Get-AzureRMVirtualNetwork -Name $VNetName -ResourceGroupName $vNetResourceGroupName | Set-AzureRmVirtualNetwork
$Interface1 = New-AzureRmNetworkInterface -Name $InterfaceName1 -ResourceGroupName $ResourceGroupName -Location $Location -SubnetId $VNet.Subnets[$DepSub1].Id -PublicIpAddressId $PIp.Id
$Interface2 = New-AzureRmNetworkInterface -Name $InterfaceName2 -ResourceGroupName $ResourceGroupName -Location $Location -SubnetId $VNet.Subnets[$DepSub2].Id
} else
{
Write-Host "Skipping Public IP creation..."
$VNet = Get-AzureRMVirtualNetwork -Name $VNetName -ResourceGroupName $vNetResourceGroupName | Set-AzureRmVirtualNetwork
$Interface1 = New-AzureRmNetworkInterface -Name $InterfaceName1 -ResourceGroupName $ResourceGroupName -Location $Location -SubnetId $VNet.Subnets[$DepSub1].Id
$Interface2 = New-AzureRmNetworkInterface -Name $InterfaceName2 -ResourceGroupName $ResourceGroupName -Location $Location -SubnetId $VNet.Subnets[$DepSub2].Id
}
$VirtualMachine = New-AzureRmVMConfig -VMName $VMName -VMSize $VMSize
$VirtualMachine = Set-AzureRmVMPlan -VM $VirtualMachine -Name pfsense-router-fw-vpn-225 -Publisher netgate -Product netgate-pfsense-appliance
$VirtualMachine = Set-AzureRmVMOperatingSystem -VM $VirtualMachine -linux -ComputerName $VMName -Credential $Credential1
$VirtualMachine = Set-AzureRmVMSourceImage -VM $VirtualMachine -PublisherName netgate -Offer netgate-pfsense-appliance -Skus pfsense-router-fw-vpn-225 -Version "latest"
$VirtualMachine = Add-AzureRmVMNetworkInterface -VM $VirtualMachine -Id $Interface1.Id -Primary
$VirtualMachine = Add-AzureRmVMNetworkInterface -VM $VirtualMachine -Id $Interface2.Id
$OSDiskName = $VMName + "OSDisk"
$OSDiskUri = $StorageAccount.PrimaryEndpoints.Blob.ToString() + "vhds/" + $OSDiskName + ".vhd"
$VirtualMachine = Set-AzureRmVMOSDisk -VM $VirtualMachine -Name $OSDiskName -VhdUri $OSDiskUri -CreateOption "FromImage" -Caching $osDiskCaching
}
Create VM	try {
Write-Host "Starting Azure VM Creation"
New-AzureRmVM -ResourceGroupName $ResourceGroupName -Location $Location -VM $VirtualMachine | ft "StatusCode"
}
catch {
    Write-Host -foregroundcolor Yellow `
    "$($_.Exception.Message)"; `
    continue 
}
Finally {}
Add Extensions	If($ExtVMAccess -eq "True")
{
Write-Host "VM Access Agent VM Image Preparation in Process"
Set-AzureRmVMExtension -ResourceGroupName $ResourceGroupName -VMName $VMName -Name "VMAccess" -ExtensionType "VMAccessAgent" -Publisher "Microsoft.Compute" -typeHandlerVersion "2.0" -Location Westus -Verbose
Set-AzureRmVMAccessExtension -ResourceGroupName $ResourceGroupName -VMName $VMName -Name "VMAccess" -Location Westus -Verbose
Get-AzureRmVMExtension -ResourceGroupName $ResourceGroupName -VMName $VMName -Name "VMAccess"
}
If($ExtMSAV -eq "True")
{
Write-Host "MSAV Agent VM Image Preparation in Process"
Set-AzureRmVMExtension  -ResourceGroupName $ResourceGroupName -VMName $VMName -Name "MSAVExtension" -ExtensionType "IaaSAntimalware" -Publisher "Microsoft.Azure.Security" -typeHandlerVersion 1.4 -Location $Location
Set-AzureRmVMAccessExtension -ResourceGroupName $ResourceGroupName -VMName $VMName -Name "MSAVExtension" -Location Westus
Get-AzureRmVMExtension -ResourceGroupName $ResourceGroupName -VMName $VMName -Name "MSAVExtension" -Status
}
If($ExtCustScript -eq "True")
{
Write-Host "Updating server with custom script"
Set-AzureRmVMCustomScriptExtension -Name "CustScript" -ResourceGroupName $ResourceGroupName -Run "CustScript.ps1" -VMName $VMName -FileUri $StorageName -Location $Location -TypeHandlerVersion "1.1"
Get-AzureRmVMCustomScriptExtension -ResourceGroupName $ResourceGroupName -Name "CustScript"
}
If($ExtAzureDiag -eq "True")
{
Write-Host "Adding Azure Enhanced Diagnostics"
Set-AzureRmVMAEMExtension -ResourceGroupName $ResourceGroupName -VMName $VMName -WADStorageAccountName $StorageName
Get-AzureRmVMAEMExtension -ResourceGroupName $ResourceGroupName -VMName $VMName
}


