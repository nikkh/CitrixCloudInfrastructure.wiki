This template accepts just three parameters but creates a full virtual data centre to act as a Citrix Cloud resource location.

The parameters are:  

* POCENVIRONMENTNAME Forms the root for all naming for the environment (for example ccpoc)
* ADMINPASSWORD Is the local admin password for all machines, and the password for the domain admin
* VIRTUALNETWORKADDRESSRANGE Is the CIDR /16 range for the virtual network

The parameters are exploded out (hopefully using sensible defaults) to deliver a virtual network with 3 subnets.  

**The admin user that will be created is POCENVIRONMENTNAME && admin.** (e.g. ccpocadmin).  

Read the full [[inventory|inventory]] of what will be created.

You will also need to choose the subscription and resource group, and also accept the terms and conditions. All resources will be created in the location referenced by the resource group. 

Note that the template is **idempotent**.  If you don't make manual changes to the created resources, then you can re-run the template after making changes and the updates will be reflected in the resources.