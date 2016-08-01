Create a Host Connection to Microsoft Azure Resource Manager
Refer to the Create a Site and Connections and Resources articles for complete information about all pages in the wizards that create a site or connection. The following information covers only details specific to the Windows 10 on Azure Resource Manager VDI Preview connection. 
Authenticate to Azure Resource Manager to create a new service principal
Before you start, make sure:
•	You have a user account in your subscription’s Azure Active Directory tenant
•	The Azure AD user account is also a co-administrator for the Azure subscription you want to use for provisioning resources
•	Have your Azure Active Directory credentials and your subscription ID available
Open the Add Connection and Resources dialog
•	Sign in to apps.cloud.com
•	Click Manage to the right of XenApp and XenDesktop Service to display Citrix Studio.
•	Click Hosting in the left pane under Configuration
•	Click Add Connection and Resources in the right pane under Actions 
On the Connection page:
•	Select Create a new Connection, enter your Microsoft Azure subscription ID and a connection name (optional), and click Create new… This displays the Citrix XenDesktop Microsoft authentication dialog. 
○	Select Use an existing Connection and select the connection from the dropdown if you previously created a connection to Microsoft Azure that you want to use for this preview.
•	Enter the user name and password for the Microsoft Azure Active Directory user. Citrix Cloud creates a service principal who has rights to create and manage machines for this subscription.
On the Region page, select the region where your Microsoft Azure resource group is located.
On the Network page:
•	Enter a name for the resources (TIP: If you entered a Connection name on the first page, use this for the Resources name)
•	Select the virtual network for your Microsoft Azure resource group
•	Select the subnets to use for this connection
