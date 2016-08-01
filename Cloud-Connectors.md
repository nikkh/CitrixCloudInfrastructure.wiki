A Citrix Cloud Connector is a Citrix component that is installed to facilitate the administration and control of Resource Locations from Citrix Cloud. [This article provides a good overview of the role of the Citrix Cloud Connector](http://docs.citrix.com/en-us/workspace-cloud/what-is-a-workspace-cloud-connector.html)

This template creates two windows servers in an availability set called ccAvailabilitySet. The servers are suffixed -CC1 and -CC2.

**At present the cloud connector software must be installed manually on each machine.** [Installation instructions can be found here] (http://docs.citrix.com/en-us/workspace-cloud/what-is-a-workspace-cloud-connector/workspace-cloud-connector-technical-details.html).  This page will be useful to anyone thinking of extending the template to automatically install the cloud connector software as described in this [issue](https://github.com/nikkh/CitrixCloudInfrastructure/issues/3)

**If you need to re-install the Citrix Cloud Connector, remove the old version first.  I tried to re-install over the top, and I got connectivity errors**

