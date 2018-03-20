# Deploy

1. Copy repository clone URL - https://github.com/AvyanConsultingCorp/azure-security-scenarios.git
1. Go to Edge Browser and Open [Azure Cloud Shell](https://shell.azure.com/)
1. Change directory to CloudDrive directory
`cd $Home\CloudDrive `
1. Clone Azure-Security-Scenarios repos to CloudDrive.
`git clone https://github.com/AvyanConsultingCorp/azure-security-scenarios.git`

# Attack

Attack on VM without an Endpoint Protection.

1. Go to Azure Portal --> Select Resource Groups services --> Select Resource Group - "case-no-virus-attack-on-vm-workload"

2. Select VM with Suffix '-0' 

![vm-without-endpointprotection](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/vm-wo-endpoint-protection.PNG)

3. On Properties Page --> Click Connect to Download RDP file --> Save and Open RDP file.
![access-vm-0](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/access-vm-0.png)

4. Enter Username **vmadmin **and refer `virus-attack-on-vm\templates\azuredeploy.parameters.json` for deployment password.

5. Open Server Manager and Disable Internet Explorer Enhanced Security Configuration.
![disable-internet-explorer-enhanced-security-configuration](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/disable-internet-explorer-enhanced-security-configuration.png)

6. Open Internet Explorer and Download [Eicar Test Virus File](https://secure.eicar.org/eicar.com.txt)

7. If IE blocks downloading, Go to View Downloads --> Right Click on File and Select Download Unsafe File.
![download-test-virus-file](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/download-test-virus-file.png)

8. You will notice that Virus file gets downloads successfully on VM.

# Prevention

# Detection

# Mitigation

# Remediation