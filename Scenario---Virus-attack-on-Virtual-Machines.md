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

1. Select VM with Suffix '-0' 

![vm-without-endpointprotection](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/vm-wo-endpoint-protection.PNG)

1. On Properties Page --> Click Connect to Download RDP file --> Save and Open RDP file.
Image

1. Enter Username **vmadmin **and refer `virus-attack-on-vm\templates\azuredeploy.parameters.json` for deployment password.



# Prevention

# Detection

# Mitigation

# Remediation