[SQL Injection](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/develop/scenarios/sql-injection-attack-on-webapp/documentation/webapp-sql-injection.md)# Deploy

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

`.\deploy-azuresecurityscenarios.ps1 -Scenario "sql-injection-attack-on-webapp" -Command Deploy  -Verbose`

1. However, if you are running on a local machine pass additional parameters to connect to subscription and run the deployment.

`.\deploy-azuresecurityscenarios.ps1 -SubscriptionId <subscriptionId> -UserName <username> -Password <securePassword> -Scenario "sql-injection-attack-on-webapp" -Command Deploy   -Verbose`

# Attack



# Prevention

Azure Security Center gives you recommendations and also allows you to perform remediation steps from the console itself.

1. Go to Home > Security Center - Overview > 

  
# Attack & Detection

 
 

## Detection using Endpoint protection client

 

## Detection using centralised OMS.

1. Go to **Azure Portal** --> navigate to resource group **<case no>-virus-attack-on-vm**
![log-analytics](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/log-analytics.png)

1. Go to **Log analytics** --> Click on **Log Search** --> Type query `search "eicar"`
![log-search](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/log-search.png)

![search-eicar](https://github.com/AvyanConsultingCorp/azure-security-scenarios/blob/master/scenarios/virus-attack-on-vm/documentation/images/search-eicar.png)

You will notice events related to Quarantined items. It might take few minutes for OMS to pull logs from virtual machine, so if you don't get any search results, please try again after sometime.

References -

 


