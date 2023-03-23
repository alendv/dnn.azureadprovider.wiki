# The Extensiblity Module

The Extensibility module allows you to implement your own plug-ins into the provider by interacting with its interfaces. Here you will find a list with each of the these interfaces, their functions and instructions on how to use them.

## LoginValidation: OnTokenReceived
This function gets executed whenever you login. It's useful to alter what happens during the login process depending on the values provided.

```c#
public void OnTokenReceived(string authToken, HttpContext context)
```

### Example: Making a tenant whitelist

Let's say we only want users from a specific range of tenants to be able to login. First, we could add something like this inside the ``<AppSettings>`` section of the ``web.config`` file. Each "tid" would be a tenant ID and each ";" would act as a separator.

``<add key="ValidTenantIds" value="tid1;tid2;tid3..." />``

Then we could implement the following logic inside the function:

```c#
public void OnTokenReceived(string authToken, HttpContext context)
{
    // Get current tenant ID
    var jwtSecurityToken = new JwtSecurityToken(authToken);
    var claim = jwtSecurityToken.Claims.FirstOrDefault(c => c.Type.ToLower() == "tid");
    
    // Get the list of valid tenant IDs from web.config
    var tenantIds = Utils.GetAppSetting("ValidTenantIds").Split(';');

    // If the current tenant ID matches one of the valid tenant IDs, end the function
    // and proceed with the rest of the code without taking any action to block the user
    for (var i = 0; i < tenantIds.Count(); i += 1)
    {
        if (claim.Value == tenantIds.ElementAt(i))
        {
            return;
        }
    }

    // Otherwise, throw an error to block the user
    throw new SecurityTokenException($"The user is not authorized to log in to this environment");
}
```

### Installing your plug-in
1. Make a DNN website and install version 4.2.0 or higher of the **dnn.azureadprovider** extension on it.
2. Build the project and copy the DLL to the **bin** folder of your DNN website.
3. Add the following line to the ``<appSettings>`` section of your website's **web.config** file.
```
<add key="LoginValidationProvider" value="YourPluginName.LoginValidation, YourPluginName" />
```