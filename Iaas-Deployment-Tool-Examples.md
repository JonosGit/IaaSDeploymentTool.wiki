
.\azdeploy.ps1 -VM pfsense -Image pfsense -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.9 -Nic2 10.120.2.7

.\azdeploy.ps1 -vm check01 -image check -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 6 -sub2 7 -configip dual -avset $true

.\azdeploy.ps1 -VM barr001 -Image barrahourngfw -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.11 -Nic2 10.120.2.11

.\azdeploy.ps1 -VM barr002 -Image barrahourspam -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.12 -Nic2 10.120.2.12

.\azdeploy.ps1 -VM f5app01 -Image f5appfire -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.13 -Nic2 10.120.2.13

.\azdeploy.ps1 -VM f5lb01 -Image f5bigip -Rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -sub2 3 -ConfigIPs StatPvtNoPubDual -Nic1 10.120.1.16 -Nic2 10.120.2.16

.\azdeploy.ps1 -vm free001 -image free -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 7 -configip single

.\azdeploy.ps1 -vm chef001 -image chef -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 4 -configip single -AddFQDN $True -fqdn 'cheff01'

.\azdeploy.ps1 -vm mongo003 -image mongodb -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 3 -sub2 4 -ConfigIPs PvtDualStat -nic1 10.120.2.73 -PvtIPNic2 10.120.3.47 -avset $True -NSGEnabled $True

.\azdeploy.ps1 -vm lamp001 -image lamp -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 5 -ConfigIPs StatPvtNoPubSingle -nic1 10.120.4.7 -NSGEnabled $True

.\azdeploy.ps1 -vm win016 -image w2k16 -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 5 -ConfigIPs PvtSingleStat -nic1 10.120.4.169 -AddFQDN $True -fqdn mysadl1

.\azdeploy.ps1 -vm nodejs1 -image nodejs -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 4 -ConfigIPs Single -AddFQDN $True -fqdn mysada2

.\azdeploy.ps1 -vm ubu001 -image ubuntu -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 4 -ConfigIPs Single -AddFQDN $True -fqdn myssda1

.\azdeploy.ps1 -vm free8t -image free -rg ResGrp -vnetrg ResGrp -vnet vnet -NSGEnabled $True -sub1 3 -ConfigIPs Single -avset $True

.\azdeploy.ps1 -vm hadoop01 -image hadoop -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 5 -ConfigIPs Single

.\azdeploy.ps1 -vm shar2013 -image share2013 -rg ResGrp -vnetrg ResGrp -vnet vnet -NSGEnabled $True -sub1 3 -ConfigIPs Single -avset $True -AvailSetName myavail1

.\azdeploy.ps1 -vm suse67x -image suse -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 4 -ConfigIPs Single -AzExtConfig linuxOsPatch

.\azdeploy.ps1 -vm win018 -image w2k12 -rg ResGrp -vnetrg ResGrp -vnet vnet -ConfigIPs Single -AzExtConfig msav

.\azdeploy.ps1 -vm cent8dy -image centos -rg ResGrp -vnetrg ResGrp -vnet vnet -NSGEnabled $True -sub1 4 -ConfigIPs NoPubDual -avset $True -AzExtConfig diag

.\azdeploy.ps1 -vm jenk001 -image jenkins -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 2 -ConfigIPs Single -NSGEnabled $True -AzExtConfig diag

.\azdeploy.ps1 -vm ngnix01 -image nginxstack -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 3 -ConfigIPs Single -AzExtConfig linuxOsPatch

.\azdeploy.ps1 -vm postsq1 -image postgressql -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 3 -ConfigIPs Single -AzExtConfig linuxbackup

.\azdeploy.ps1 -vm win009 -image w2k12 -rg ResGrp -vnetrg ResGrp -vnet vnet -NSGEnabled $True -sub1 6 -sub2 7 -ConfigIPs Dual -AddFQDN $True -fqdn mysadl54 -AzExtConfig msav

.\azdeploy.ps1 -vm elk001 -image elastics -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 3 -ConfigIPs Single -AzExtConfig diag  
.\azdeploy.ps1 -vm solar001 -image solarwinds -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 3 -ConfigIPs Single

.\azdeploy.ps1 -vm red67y -image red67 -rg ResGrp -vnetrg ResGrp -vnet vnet -NSGEnabled $True -sub1 4 -ConfigIPs StatPvtNoPubSingle -nic1 10.120.3.16 -AzExtConfig linuxbackup

.\azdeploy.ps1 -vm red72y -image red72 -rg ResGrp -vnetrg ResGrp -vnet vnet -NSGEnabled $True -sub1 3 -ConfigIPs StatPvtNoPubSingle -nic1 10.120.2.145 -AzExtConfig linuxOsPatch

.\azdeploy.ps1 -vm shar2016 -image share2016 -rg ResGrp -vnetrg ResGrp -vnet vnet -NSGEnabled $True -sub1 5 -ConfigIPs Single

.\azdeploy.ps1 -vm suse8y -image suse -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 6 -ConfigIPs PvtSingleStat  -nic1 10.120.5.132

.\azdeploy.ps1 -vm sql007 -image sql2016 -rg ResGrp -vnetrg ResGrp -vnet vnet -sub1 5 -ConfigIPs PvtSingleStat -nic1 10.120.4.197
