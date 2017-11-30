# Logic App Test manager

Add the below app settings to your C# test project app.config. Replace the xx with the correct values from your azure subscription. 

Below settings have to be added to your app.config file

`<appSettings>
    <add key="SubscriptionId" value="XXXXXX" />
    <add key="TenantId" value="XXX" />
    <add key="WebApiApplicationId" value="XXX" />
    <add key="Secret" value="XXXX" />

  </appSettings>`