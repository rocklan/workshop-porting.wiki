Welcome to the workshop-porting wiki!

To get started you'll need the following:

* Sql Server (express is fine) or LocalDB
* Dotnet Core SDK 3.1
* [Dotnet Framework SDK 4.7.2](https://dotnet.microsoft.com/download/dotnet-framework/thank-you/net472-developer-pack-offline-installer)
* Visual Studio Professional
* IIS and [ARR](https://www.iis.net/downloads/microsoft/application-request-routing)

Then clone this repository and compile. Run the DB scripts which are located here:

`src/LachlanBarclayNet/Classes/DbModel/db.sql`

and create a new file name `connectionstrings.config` in the same folder as your web.config. 

```
<?xml version="1.0" encoding="utf-8"?>
<connectionStrings>
    <add name="LbNet" connectionString="data source=localhost;initial catalog=lachlanbarclaynet;user id=lachlanbarclaynetuser;password=mypassword;MultipleActiveResultSets=True;App=LbNet" providerName="System.Data.SqlClient" />
</connectionStrings>
```

Your app should be up and running. If not, check the following:

* Make sure IIS is registered to run ASP.NET: `dism /online /enable-feature /featurename:IIS-ASPNET45 /all`
* Make sure IIS (at the server level) feature delegation allows overriding of Handler Mappings, Authentication, ISAPI filters and Modules
* If you are still getting errors, disable `<customErrors>` by setting `mode='Off'` in your `web.config`, and then remove the `<httpErrors>` section
* Check that SQL Server Properties (at the server level) has "SQL Server and Windows Authentication mode" set under `Security`
* Check that the Sql server Login "lachlanbarclaynetuser" has access to the lachlanbarclaynet DB (set it to dbo)

On the workshop day we will start with [[Moving-to-EFCore|Moving-to-EFCore]]