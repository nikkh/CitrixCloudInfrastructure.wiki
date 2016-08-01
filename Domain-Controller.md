The template creates a single domain controller, suffixed -AD.  The domain will be called POCENVIRONMENTNAME.local. (e.g. ccpoc.local). All VMs created by the template are joined to this domain.

The domain controller has a static IP x.x.0.4 and this domain controller is specified as the DNS Server for ccpocVNet.

Assuming an environment name of ccpoc, you can logon to any machine in the environment with ccpoc.local\ccpocadmin together with the password youspecified in the [[parameters|parameters]].

I actively removed the load balancer and additional domain controller that we in the template I used as a base. I also removed the availability set. I'm considering outing them back in at present. What do you think? 