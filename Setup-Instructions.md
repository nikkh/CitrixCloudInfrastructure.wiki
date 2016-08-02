> If you haven't already done so, [watch this demo of Citrix Cloud](https://www.youtube.com/watch?v=88yLLw-XRKA) and [request a Citrix trial](http://onboarding.cloud.com/?utm_medium=referral&utm_source=citrix.com&utm_campaign=cwc-citrix.com+-+wwwb0515cwc_testdrive_promo).  you can see the status of the request via the Citrix site.  Once your request has been approved...   

Follow these steps to create a working Citrix Cloud POC on Azure:

1. [Run this template](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fnikkh%2FCitrixCloudInfrastructure%2Fmaster%2FCitrixCloudInfrastructure%2FTemplates%2FBuildResourceLocation.json).  Ensure you make a note of the local admin password you set in the parameters, and the dns name of the public IP for the jump box which is created by the template.  

1. Log onto the jump box and test connectivity by RDP to the private IP Address of each of the other 5 servers.  

1. Install the VDA connector on each of the VDA Servers. See [[VDA Servers|VDA Servers]] for more details. 

1. Install the Citrix cloud connector software on each of the cloud connector boxes.  See [[Cloud Connectors|Cloud Connectors]]  for more details. You can [[Check your Cloud Connector setup|Check your Cloud Connector Setup]].

1. [[Define a service principal in Azure AD|Define a service principal in Azure AD]].  This service principal will be used by Citrix Cloud to authenticate to your Azure subscription to access resources.

1. In [Citrix Studio](https://apps.cloud.com/manage?ftu=xendesktop) configure a connection to your resource location.  See [[Configuring your XenDesktop Service|Configuring your XenDesktop Service]].

1. In [Citrix Studio](https://apps.cloud.com/manage?ftu=xendesktop) add a new machine catalogue.  See [[Adding a machine catalogue|Adding a machine catalogue]].

1.  In [Citrix Studio](https://apps.cloud.com/manage?ftu=xendesktop) create a new delivery group.  See [[Creating a delivery group|Creating a delivery group]].

1.  In [Citrix Cloud](https://apps.cloud.com/) configure your workspace.  See [[Creating a wworkspace|Creating a workspace]].
 

