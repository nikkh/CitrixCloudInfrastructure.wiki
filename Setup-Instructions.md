Follow these steps to create a working Citrix Cloud POC on Azure:

1. [Run this template](https://portal.azure.com/#create/Microsoft.Template/uri/https%3A%2F%2Fraw.githubusercontent.com%2Fnikkh%2FCitrixCloudInfrastructure%2Fmaster%2FCitrixCloudInfrastructure%2FTemplates%2FBuildResourceLocation.json).  Ensure you make a note of the local admin password you set in the parameters, and the dns name of the public IP for the jump box which is created by the template.  
1. Log onto the jump box (ccpoc\ccpocadmin) and test connectivity by RDP to the private IP Address of each of the other 5 servers.  
1. If you haven't already done so, [watch this demo of Citrix Cloud](https://www.youtube.com/watch?v=88yLLw-XRKA) and [sign up for a Citrix trial](http://onboarding.cloud.com/?utm_medium=referral&utm_source=citrix.com&utm_campaign=cwc-citrix.com+-+wwwb0515cwc_testdrive_promo).  you can see the status of the request via the Citrix site.  Once your request has been approved...   
1. Install the VDA connector on each of the VDA Servers. See [[VDA Servers|VDA Servers]] for more details. 
1. Install the Citrix cloud connector software on each of the cloud connector boxes.  See [[Cloud Connectors|Cloud Connectors]]  for more details.
    Once you have installed the Citrix Cloud Connector software on both of your cloud connector VMs, you will have a new resource location defined in your Citrix cloud.

    ![a resource location defined in citrix cloud](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/cc-resourcelocation.png)

    __Note: I renamed the my resource location to related to the Azure region where my infrastructure is deployed.  
    
    At this point you should also see that your resource domain (from your Azure resource location) is now available in Citrix Cloud:
    
    ![azure domain accessible from citrix cloud](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/cc-idam-domain.png)
1. Go to the Citrix Cloud XenApp and XenDesktop service admin page and [set up the service](https://apps.cloud.com/manage?ftu=xendesktop) **Nick: I am currently stuck at this point.  I am having problems with both mechanisms for authenticating to Azure and this has also regressed slightly so that it is not possible to start the studio at all at present.  I am talking to Citrix support to try to resolve and will update this page as soon as I have any information**