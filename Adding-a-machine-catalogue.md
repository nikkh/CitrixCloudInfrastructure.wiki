Machine Catalogs are collections of physical or virtual machines that can be assigned to users.  Catalogs are created from master images.  The [[VDA Servers|VDA Servers]] created in our POC environment can serve as a master image.  You installed the Citrix VDA Agent on these servers in a previous step.

> At this point you can access the VDA Servers and install additional software for use in the remainder of the POC.  I installed Freemind.  For a more complete POC you may want to install a Line of Business Application on an additional subnet and install the client on a VDA Server. You could even install the line of business application in a different data centre and connect to it using a Site to Site VPN.

1. In [Citrix Studio](https://apps.cloud.com/manage?ftu=xendesktop), in the left pane, select citrix studio -> machine catalogs. In the action pane on the right, select 'add machine catalog'. Click 'next' on the welcome screen.

1. On the next screen,  select 'server os' and click next

1. On the next [screen](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog03.png) select the options for:
    * The machine catalog will use 'machines that are power managed'
    * Deploy machines using 'Citrix machine creation services'
    Click 'Next'.

1. Ensure the VDA Server you are going to use as a master image is 'stopped (Deallocated)' in the Azure Portal.

1. On the [Master Image screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog04.png) choose the expand the node for resource group, storage account, container=vhds and select the VHD file for the VDA Server you wish to use as the master image. Click 'next'.

1. On the [Storage Type screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog05.png) select Standard-LRS (unless you have modified the template to use premium storage). Click 'next'.

1. On the [Virtual Machines screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog06.png) choose the number and size of virtual machines you wish to create based on this master image.  Click Next.

    **These machines will be created in your subscription under a new Citrix-generated resource group**

1. On the [Network Interface Cards screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog07.png) you can additional NIC to each newly created machine (perhaps allocated to a different subnet).  It's probably easiest first time through to accept the defaults. Click Next.

1. On the [Active Directory Computer Accounts screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog08.png) you can specify whether the newly created machines use new or existing accounts in active directory.  I chose to create new accounts in the default OU, in the domain created by the POC ARM Template.  You can also choose a pattern for the name of the newly generated machines.   Click Next.

1. On the [Domain Credentials screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog09.png) specify the domain administrator credentials created by the POC ARM Template .   Click Next.

1. On the [Summary screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog10.png) specify a name for the machine catalog, and a brief description.   Click Finish.

**The machine catalog will be created.  This is a long running process.  The length of time will be primarily dependent on the number of machines you specified** If all is successful, your machine catalog will be available in Citrix studio.

![machine catalog in citrix studio](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog11.png)








