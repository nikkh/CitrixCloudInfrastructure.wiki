Follow these steps to create a working Citrix Cloud POC on Azure:

1. [Run this template](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fnikkh%2FCitrixCloudInfrastructure%2Fmaster%2FCitrixCloudInfrastructure%2FTemplates%2FBuildResourceLocation.json).  Ensure you make a note of the local admin password you set in the parameters and the dns name of the created public IP for the jump box.  
1. Log onto the jump box (ccpoc\ccpocadmin) and test connectivity by RDP to the private IP Address of each of the other 5 servers.  
1. If you haven't already done so, [watch this demo of Citrix Cloud](https://www.youtube.com/watch?v=88yLLw-XRKA) and [sign up for a Citrix trial](http://onboarding.cloud.com/?utm_medium=referral&utm_source=citrix.com&utm_campaign=cwc-citrix.com+-+wwwb0515cwc_testdrive_promo)  
1. Install the Citrix cloud connector software on each of the cloud connector boxes.  See [[Cloud Connectors|Cloud Connectors]]  for more details.