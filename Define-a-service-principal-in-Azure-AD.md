Citrix Cloud supports dynamically creating a service principal at the time of connecting to an azure subscription and also reusing an existing principal. We'll be creating one upfront and re-using for our connection.

Logon to the [Azure Classic Portal](http://manage.windowsazure.com) and select to manage the azure active directory associated with the subscription where you ran the template to create your POC environment.  

Make a note of the tenant id for the azure AD.  The easiest way to identify this is to look at the endpoints and copy the federation metadata url: https://login.microsoftonline.com/**xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx**/federationmetadata/2007-06/federationmetadata.xml.  Extract the tenant id from the url: xxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxx.

Choose the applications tab and click 'add'.

In the resultant wizard name your application (something like CitrixCloud), specify signnurl and app id uri.  it doesn't really matter what you use here - maybe use https://apps.cloud.com.  Your application will be added.  Choose 'configure'.

Make a note of the client id. In the keys section, choose a duration (e.g. 1 year), then choose 'Save'.  Make a note of the key value.

When authenticating using this service principal you will need to know 4 key pieces of information:

1. Subscription Id
1. Tenant Id
1. Client Id
1. Key Value

Switch to the [Azure Portal](https://portal.azure.com).  Select your subscription. Click the access icon.  On the resultant users blade, click 'add'.  Select the role 'Owner' ('Contributor' should also work).  On the resultant 'Add Users' blade search for the application name you created earlier (e.g. CitrixCloud) and select that to add the user to the role.
