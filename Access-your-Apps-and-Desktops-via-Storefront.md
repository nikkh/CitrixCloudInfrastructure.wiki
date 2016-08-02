StoreFront authenticates users to sites hosting resources and manages stores of applications and desktops that users access. It hosts your enterprise application store, which lets you give users self-service access to app and desktops you make available to them. It also keeps track of users' application subscriptions, shortcut names, and other data to ensure they have a consistent experience across multiple devices.

> For your POC your can use a cloud hosted storefront to get going.  This storefront does not support external users (the client machine must be on the same network as the Citrix resources.  If you want to enable external access you will need to look at introducing a NetScaler into the architecture created by this ARM Template.  Contributions gratefully received :-)

To use a cloud-hosted storefront, login to the POC jump box.  Your storefront URL is dependent on your Citrix trial account, and will be in the format of https://xxxxxx.xendesktop.net. Open this Url in a browser.  You will be prompted to install Citrix Receiver - you will need to do this. You will then be presented with the storefront logon screen:

![Storefront Logon Screen](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/UsingStorefront02.png)

Logon with one of the users that you defined as subscribers for the workspace.  I used ccpoc.local\ccpocadmin. Storefront then displays the services that are available to the current user.

![storefront services](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/UsingStorefront03.png)

That's it! You have your very own working Citrix Cloud POC, and you are ready to build out mre sophisticated scenarios, and prove the points that are important to your organisation.

![Running Citrix Services in a POC Virtual Machine](https://github.com/nikkh/CitrixCloudInfrastructure/blob/master/CitrixCloudInfrastructure/assets/UsingStorefront04.png)