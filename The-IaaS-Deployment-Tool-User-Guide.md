This guide is intended to get you up and running with the iaas_deployment_tool.ps1 script in a little under 5 minutes. Let’s get through the painful stuff first.

1.	The script requires Azure PowerShell version 2.0 or newer in order to run. If the script is executed with an older version of PowerShell you will see an error indicating the version is not correct. Please update to 2.x or newer and re-run the script if this occurs.

2.	Within the script there is a function called ‘VerifyProfile’ which contains a parameter for a file path and json file.  $ProfileFile = "C:\temp\profile.json" . If you are leveraging a json file for authentication “Select-AzureRmProfile -Path $ProfileFile” currently for other scripts you can use the same json here to automate the login of your account to azure when the script is run. If you haven’t yet used this capability login to Azure using ‘Add-AzureRmAccount’ and execute the command save-azurermprofile -Path (Local path on your workstation). Update the parameter above with the filename and path you saved the json to and you will be able to login using the saved profile json. Otherwise you will be prompted for your credentials at run-time.

3.	Note that a .log file will be created in the directory the script is executed in.
