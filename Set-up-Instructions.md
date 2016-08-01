Follow these steps to create a working Citrix Cloud POC on Azure:

1. [Run this template](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fnikkh%2FCitrixCloudInfrastructure%2Fmaster%2FCitrixCloudInfrastructure%2FTemplates%2FBuildResourceLocation.json).  Ensure you make a note of the local admin password you set in the parameters and the dns name of the created public IP for the jump box.  
1. Log onto the jump box (ccpoc\ccpocadmin) and test connectivity by RDP to the private IP Address of each of the other 5 servers.