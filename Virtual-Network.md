The template creates single virtual network called ccpocVNet.  This is an isolated virtual network in an Azure region.  There is no network gateway, access is via the [[jump box][jump box].  The network will contain 3 subnets:

* adsubnet (x.x.0.0/24). Contains the domain controller (ccpoc-AD) for domain ccpoc.local with a static ip address x.x.0.4. 
* cloudconnectorsubnet (x.x.1.0/24).  Contains the cloud connector boxes (ccpoc-CC1 and ccpoc-CC2) with dynamic IP addresses.  It is currently necessary to manually install the cloud connector software, but feel free to update the template to automate this using DSC...  
* vdasubnet (x.x.2.0/24).  Contains the VDA Servers for the POC.  

The [[Domain Controller|Domain Controller]] is the DNS Server for this Vnet.  

The template doesn't yet define any [network security groups](https://azure.microsoft.com/en-gb/documentation/articles/virtual-networks-nsg/).  Feel free to add some :-)

