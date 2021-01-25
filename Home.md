Welcome to the workshop-porting wiki!

To get started you'll need the following:

* Sql Server (express is fine) or LocalDB
* Dotnet Core SDK 3.1
* Dotnet Framework SDK 4.7.2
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

Your app should be up and running. Now get started on [[Moving-to-EFCore|Moving-to-EFCore]]