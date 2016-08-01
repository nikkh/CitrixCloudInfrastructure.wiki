A Citrix Cloud Connector is a Citrix component that is installed to facilitate the administration and control of Resource Locations from Citrix Cloud. [This article provides a good overview of the role of the Citrix Cloud Connector](http://docs.citrix.com/en-us/workspace-cloud/what-is-a-workspace-cloud-connector.html)

This template creates two windows servers in an availability group called ccAvailabilityGroup. The servers are suffixed -CC1 and -CC2.

**At present the cloud connector software must be installed manually on each machine.** [Installation instructions can be found here] (http://docs.citrix.com/en-us/workspace-cloud/what-is-a-workspace-cloud-connector/workspace-cloud-connector-technical-details.html).  This page will be useful to anyone thinking of extending the template to automatically install the cloud connector software as described in this [issue](https://github.com/nikkh/CitrixCloudInfrastructure/issues/3)

Once you have installed the Citrix Cloud Connector software on both of your cloud connector VMs, you will have a new resource location defined in your Citrix cloud.

![a resource location defined in citrix cloud](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/cc-resourcelocation.png)

Note: I renamed the my resource location to related to the Azure region where my infrastructure is deployed.