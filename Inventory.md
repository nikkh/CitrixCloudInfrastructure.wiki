### Storage Accounts
Storage account names need to be unique, so they are named according to the environment name and a unique string.  The template creates two storage accounts.  
* ccpocodw5in7qcwuni: The main storage account.  Holds a container called vhds that stores disks for all virtual machines
* ccpocodw5in7qcwunidiag: diagnostic storage account.  contains boot diagnostics for each machine. 

This approach is not ideal [This issue explains why](https://github.com/nikkh/CitrixCloudInfrastructure/issues/6)

### Virtual Networks
ccpocVNet.  This is an isolated virtual network in an Azure region.  There is no network gateway, access is via the [[jump box][jump box].  The network will contain 3 subnets:

* adsubnet (x.x.0.0/24). Contains the domain controller (ccpoc-AD) for domain ccpoc.local with a static ip address x.x.0.4. 
* cloudconnectorsubnet (x.x.1.0/24).  Contains the cloud connector boxes (ccpoc-CC1 and ccpoc-CC2) with dynamic IP addresses.  It is currently necessary to manually install the cloud connector software, but feel free to update the template to automate this using DSC...  
* vdasubnet (x.x.2.0/24).  Contains the VDA Servers for the POC.  

### Public IP Addresses
ccpoc-JUMP-PIP  

### Virtual Machines
ccpoc-AD  
ccpoc-CC1  
ccpoc-CC2  
ccpoc-JUMP  
ccpoc-VDA1  
ccpoc-VDA2  

### Network Interfaces
ccpoc-AD-nic  
ccpoc-CC1-nic  
ccpoc-CC2-nic  
ccpoc-JUMP-nic  
ccpoc-VDA1-nic  
ccpoc-VDA2-nic  

### Availability Sets
ccAvailabilitySet  
jumpAvailabilitySet  
vdaAvailabilitySet 