This template accepts just three parameters but creates a full virtual data centre to act as a Citrix Cloud resource location.

The parameters are:  

* POCENVIRONMENTNAME 
* ADMINPASSWORD 
* VIRTUALNETWORKADDRESSRANGE 

The parameters are exploded out (hopefully using sensible defaults) to deliver a virtual network with 3 subnets.  There is a single domain controller and the domain name us the environment name suffixed with .local.

In the first subnet is just the do