Welcome to the workshop-porting wiki!

To get started you'll need the following installed:

* [Visual Studio](https://visualstudio.microsoft.com/downloads/) Professional or Community
* Sql Server (express is fine) or LocalDB (can be installed as a feature inside visual studio)
* [Dotnet Framework SDK 4.7.2](https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net472-developer-pack-offline-installer)
* [Dotnet Core SDK 3.1 Hosting Bundle](https://dotnet.microsoft.com/download/dotnet-core/3.1)
* IIS and [ARR](https://www.iis.net/downloads/microsoft/application-request-routing)

To install IIS and IIS ASP.NET you can run the following command:

```cmd
dism /online /enable-feature /featurename:IIS-WebServerRole /featurename:IIS-WebServerManagementTools 
dism /online /enable-feature /featurename:IIS-ManagementConsole /featurename:IIS-ASPNET45 /all
```

IIS might ask you to allow overriding of handlers and modules, do you can run these two powershell commands:

```ps
Set-WebConfiguration //System.webServer/handlers -metadata overrideMode -value Allow -PSPath IIS:/
Set-WebConfiguration //System.webServer/modules -metadata overrideMode -value Allow -PSPath IIS:/
```


Then clone this repository and compile. Run the DB scripts which are located here:

`src/LachlanBarclayNet/Classes/DbModel/db.sql`

and create a new file name `connectionstrings.config` in the same folder as your web.config. 

```
<?xml version="1.0" encoding="utf-8"?>
<connectionStrings>
    <add name="LbNet" connectionString="data source=localhost;initial catalog=lachlanbarclaynet;user id=lachlanbarclaynetuser;password=lachlanbarclaynetpassword;MultipleActiveResultSets=True;App=LbNet" providerName="System.Data.SqlClient" />
</connectionStrings>
```

Your app should be up and running. If not, check the following:

* Make sure IIS is registered to run ASP.NET: `dism /online /enable-feature /featurename:IIS-ASPNET45 /all`
* Make sure IIS (at the server level) feature delegation allows overriding of Handler Mappings, Authentication, ISAPI filters and Modules
* If you are still getting errors, disable `<customErrors>` by setting `mode='Off'` in your `web.config`, and then remove the `<httpErrors>` section
* Check that SQL Server Properties (at the server level) has "SQL Server and Windows Authentication mode" set under `Security`
* Check that the Sql server Login "lachlanbarclaynetuser" has access to the lachlanbarclaynet DB (set it to dbo)

On the workshop day we will start with [[Moving-to-EFCore|Moving-to-EFCore]]