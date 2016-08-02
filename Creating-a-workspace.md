A workspace is a collection of services that provide the tools needed for subscribers (the employees, contractors, staff members, etc.) to perform their work, regardless of what technology or products are used to architect the services.

There are two aspects to a workspace: the services that are published in the workspace; and the subscribers that the workspace is published to. Citrix Cloud administrators can use as many workspaces as they like to define the collections of services and publish these services to individuals or groups of subscribers. 

In order to access your newly created Delivery Group you will need to add it to a Workspace. You can [follow the official Citrix documentation] (https://docs.citrix.com/en-us/workspace-cloud/workspace-cloud/get-started/creating-and-publishing-a-workspace.html) or follow the steps below:

1. Logon to [Citrix Cloud] (https://citrix.cloud.com/workspaces).  You should see a screen similar to the ne below (although perhaps you wont have any workspaces already defined)
    
    ![Citrix Cloud Workspaces](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/ConfiguringYourWorkspaces02.png)
    
1. Choose the plus sign to add a new workspace.
    
    ![Defining a Citrix Cloud Workspace](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/ConfiguringYourWorkspaces01.png)
    
    Choose the Apps and Desktop services from the Delivery Group you created.  When you are happy with your services select 'Create Workspace' in the top right.

1. Add a new subscriber to the workspace. Click on your newly created workspace.  You should see the services that are available in that workspace.
    
    ![Define Subscribers for your workplace](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/ConfiguringYourWorkspaces03.png)
    
1. Select the subscribers tab. 
        
    ![Define Subscribers for your workplace](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/ConfiguringYourWorkspaces04.png)
    
1. Add users from your domain in azure as users of the workspace. I added ccpoc.local\ccpocadmin.  Then click 'publish'.  This makes the services in this workspace available to these subscribers when they logon to the storefront to access services.



