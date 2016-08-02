Machine Catalogs are collections of physical or virtual machines that can be assigned to users.  Catalogs are created from master images.  The [[VDA Servers|VDA Servers]] created in our POC environment can serve as a master image.  You installed the Citrix VDA Agent on these servers in a previous step.

> At this point you can access the VDA Servers and install additional software for use in the remainder of the POC.  I installed Freemind.  For a more complete POC you may want to install a Line of Business Application on an additional subnet and install the client on a VDA Server. You could even install the line of business application in a different data centre and connect to it using a Site to Site VPN.

1. In [Citrix Studio](https://apps.cloud.com/manage?ftu=xendesktop), in the left pane, select citrix studio -> machine catalogs. In the action pane on the right, select 'add machine catalog'. Click 'next' on the welcome screen.

1. On the next screen,  select 'server os' and click next

1. On the next [screen](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog03.png) select the options for:
    * The machine catalog will use 'machines that are power managed'
    * Deploy machines using 'Citrix machine creation services'
    Click 'Next'.

1. Ensure the VDA Server you are going to use as a master image is 'stopped (Deallocated)+ in the Azure Portal.

1. On the [Master Image screen] (https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/CreateCatalog04.png) choose the expand the node for resource group, storage account, container=vhds and select the VHD file for the VDA Server you wish to use as the master image. Click 'next'.


