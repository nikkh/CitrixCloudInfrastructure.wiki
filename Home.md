Welcome to the CitrixCloudInfrastructure wiki![[Architecture|Architecture]]

Here's thinking out loud about where to go next:

Create 2 Cloud Connector Servers and add them to an availability set
Ideally domain join them.
consider silent install of cloud connector software

Create 2 VDA Servers and add them to an availability set
ideally domain join them
consider silent install of VDA stuff

** Consider splitting the VMs over different storage accounts...
** Consider creating a separate machine with a public IP and DNS name as a jumpbox and taking public IPs off all other boxes.
** Definitely look into naming conventions for elements such as disks
** Reduce parameters by using string functions on the CIDR and IP Addresses for subnets.

# some smaller things to do

for ad machine - add user management features
for vda machines - add desktop experience