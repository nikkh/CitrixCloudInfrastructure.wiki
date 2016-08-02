Follow these steps to create a working Citrix Cloud POC on Azure:

1. [Run this template](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fnikkh%2FCitrixCloudInfrastructure%2Fmaster%2FCitrixCloudInfrastructure%2FTemplates%2FBuildResourceLocation.json).  Ensure you make a note of the local admin password you set in the parameters, and the dns name of the public IP for the jump box which is created by the template.  
1. Log onto the jump box (ccpoc\ccpocadmin) and test connectivity by RDP to the private IP Address of each of the other 5 servers.  
1. If you haven't already done so, [watch this demo of Citrix Cloud](https://www.youtube.com/watch?v=88yLLw-XRKA) and [sign up for a Citrix trial](http://onboarding.cloud.com/?utm_medium=referral&utm_source=citrix.com&utm_campaign=cwc-citrix.com+-+wwwb0515cwc_testdrive_promo).  you can see the status of the request via the Citrix site.  Once your request has been approved...   
1. Install the VDA connector on each of the VDA Servers. See [[VDA Servers|VDA Servers]] for more details. 
1. Install the Citrix cloud connector software on each of the cloud connector boxes.  See [[Cloud Connectors|Cloud Connectors]]  for more details. You can [[Check your Cloud Connector setup|Check your Cloud Connector Setup]].
1. [[Define a service principal in Azure AD|Define a service principal in Azure AD]].  This service principal will be used by Citrix Cloud to authenticate to your Azure subscription to access resources.
1. Go to the [Citrix Cloud XenApp and XenDesktop service admin page](https://apps.cloud.com/manage?ftu=xendesktop) to configure the service.  See [[Configuring your XenDesktop Service|Configuring your XenDesktop Service]]
1. test
 > Note: When preparing this demo it was quite common to experience a 10 minute wait after clicking on the 'Add connection and resources' ink, followed by an error message indicating a timeout.  At this time the only way to resolve this is to contact Citrix support.
