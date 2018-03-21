# Deploy

1. Copy repository clone URL - https://github.com/AvyanConsultingCorp/azure-security-scenarios.git
1. Go to Edge Browser and Open [Azure Cloud Shell](https://shell.azure.com/)
1. Change directory to CloudDrive directory 

`cd $Home\CloudDrive `

1. Clone Azure-Security-Scenarios repos to CloudDrive.

`git clone https://github.com/AvyanConsultingCorp/azure-security-scenarios.git`

1. Change directory to azure-security-scenarios
 
`cd .\azure-security-scenarios\`

1. Run below to get list of supported scenarios

`.\deploy-azuresecurityscenarios.ps1 -Help`

1. If you are using Cloud Shell you can simply pass 2 parameters to run the deployment.

`.\deploy-azuresecurityscenarios.ps1 -Scenario "virus-attack-on-vm" -Command Deploy [<Deploy | Attack | Remediate>] -Verbose`

1. However, if you are running on a local machine pass additional parameters to connect to subscription and run the deployment.

`.\deploy-azuresecurityscenarios.ps1 -SubscriptionId <subscriptionId> -UserName <username> -Password <securePassword> -Scenario <scenario> -Command Deploy [<Deploy | Attack | Remediate>] -Verbose`

# Attack

Attack on VM without an Endpoint Protection.

1. Go to Azure Portal --> Select Resource Groups services --> Select Resource Group - "prefix-virus-attack-on-vm-workload"

2. Select VM with name 'vm-without-ep'.

![vm-without-endpointprotection](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/vm-wo-endpoint-protection.PNG)

3. On Properties Page --> Click Connect to Download RDP file --> Save and Open RDP file.
![access-vm-0](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/access-vm-0.png)

4. Enter Username **vmadmin **and refer `virus-attack-on-vm\templates\azuredeploy.parameters.json` for deployment password.

5. Open Server Manager and Disable Internet Explorer Enhanced Security Configuration.
![disable-internet-explorer-enhanced-security-configuration](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/disable-internet-explorer-enhanced-security-configuration.png)

6. Open Internet Explorer and Download [Eicar Test Virus File](https://secure.eicar.org/eicar.com.txt)

7. If IE blocks downloading, Go to View Downloads --> Right Click on File and Select Download Unsafe File.
![download-test-virus-file](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/download-test-virus-file.png)

8. You will notice that Virus file gets downloads successfully on VM indicating attack was successful.

# Prevention

Azure Security Center gives you recommendations and also allows you to perform remediation steps from the console itself.

1. Go to Home > Security Center - Overview > Compute > Endpoint protection issues > Endpoint Protection not installed on Azure VMs

2. You will notice your VM with name "vm-without-ep" is listed with various other VMs which does not have endpoint protection installed.

3. Select your VM with name "vm-without-ep" and Click on Install on VM. This will install endpoint protection on the VM
![install-endpoint-protection](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/install-endpoint-protection.png)

# Attack & Detection

Anti-malware Extension (Endpoint Protection) might take 5-10 mins to get installed on a VM. Hence, you will use another VM with name "vm-with-ep" which already has Anti-malware extension installed further for our Demo. 

To perform attack follow steps mentioned previously in this article [here](https://github.com/AvyanConsultingCorp/azure-security-scenarios/wiki/Scenario---Virus-attack-on-Virtual-Machines#attack).

However, this time when you try to download Eicar virus file, it will be immediately detected and will be quarantined by endpoint protection.
![virus-attack-on-vm-1](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/virus-attack-on-vm-1.png)

## Detection using Endpoint protection client

When you try to access SCEP, you will get restricted access error. 
![restricted-access-on-endpoint-protection](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/restricted-access-on-endpoint-protection.PNG)

To access endpoint protection client, you need to clean SCEP Policy on Windows workstation or server.
1. Open **Powershell**
1. Go to 

`cd "C:\Program Files\Microsoft Security Client"`

1. then run 

`.\ConfigSecurityPolicy.exe .\CleanUpPolicy.xml`

1. Now, Go to Start --> Type **System Center Endpoint Protection** --> Go to **History** tab on SCEP Client window.
1. You will notice Eicar Test Virus file under Quarantined items.
![scep-history](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/scep-history.PNG)

## Detection using centralised OMS.

1. Go to **Azure Portal** --> navigate to resource group **<case no>-virus-attack-on-vm**
![log-analytics](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/log-analytics.png)

1. Go to **Log analytics** --> Click on **Log Search** --> Type query `search "eicar"`
![log-search](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/log-search.png)

![search-eicar](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/search-eicar.png)

You will notice events related to Quarantined items. It might take few minutes for OMS to pull logs from virtual machine, so if you don't get any search results, please try again after sometime.

References -

http://www.eicar.org/

https://docs.microsoft.com/en-us/azure/security/azure-security-antimalware

https://docs.microsoft.com/en-us/azure/operations-management-suite/operations-management-suite-overview


