This step establishes a connection between Citrix Cloud and your subscription.  This enables Citrix Cloud to create resources (such as additional new Virtual Machines) in your subscription.

1. In [Citrix Studio](https://apps.cloud.com/manage?ftu=xendesktop), in the left pane, select citrix studio -> configuration -> hosting. In the action pane on the right, select 'add connection and resources'. 

    [On this screen ...](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/AddConnection01.png) select Connection Type as Microsoft Azure (for Azure Resource Manager).  Also supply your subscription id, and a name for this connection (e.g. ccpoc connection).  Click 'use existing'. 

1. [The next screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/AddConnection02.png) captures the details of the service principal you created in [[Define a service principal in Azure AD|Define a service principal in Azure AD]]. Enter the Tenant Id in the Active Directory Id field, client id in the application id field, and the generated key in the application secret.  On return to the first screen, Click 'Next'

1. If authentication is successful, the [next screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/AddConnection03.png) will request that you specify the region containing the resources you wish to use. I ran my template to generate resources in North Europe, and that's the region I selected here. Click 'Next'.

1. Once you have selected your region the [next screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/AddConnection04.png) lets you specify the resouces that you wish to use.  Select your POC VNet and select the VDASubnet.  Click 'Next'.

If all goes well you will have created a connection from Citrix Cloud to the resurces in your subscription:
![Citrix Studio](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/AddConnection05.png)
