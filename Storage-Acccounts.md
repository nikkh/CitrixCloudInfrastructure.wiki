Storage account names need to be unique, so they are named according to the environment name and a unique string.  The template creates two storage accounts.  
* ccpocodw5in7qcwuni: The main storage account.  Holds a container called vhds that stores disks for all virtual machines
* ccpocodw5in7qcwunidiag: diagnostic storage account.  contains boot diagnostics for each machine. 

This approach is not ideal [This issue explains why](https://github.com/nikkh/CitrixCloudInfrastructure/issues/6)
