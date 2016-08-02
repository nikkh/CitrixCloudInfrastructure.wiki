This step establishes a connection between Citrix Cloud and your subscription.  This enables Citrix Cloud to create resources (such as additional new Virtual Machines) in your subscription.

In [Citrix Studio](https://apps.cloud.com/manage?ftu=xendesktop), in the left pane, select citrix studio -> configuration -> hosting. In the action pane on the right, select 'add connection and resources'.

![first create connection screen](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/AddConnection01.png)

On this screen select Connection Type as Microsoft Azure (for Azure Resource Manager).  Also supply your subscription id, and a name for this connection (e.g. ccpoc connection).  Click 'use existing'. This will enable you to authenticate using the service principal you created in [[Define a service principal in Azure AD|Define a service principal in Azure AD]].

![second create connection screen](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/AddConnection02.png)
