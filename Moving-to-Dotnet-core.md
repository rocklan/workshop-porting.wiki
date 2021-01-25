Right click on the solution and choose "Add new project". 

Choose "ASP.NET Core Web Application" and name it LachlanBarclayNetCore. 

Select "Web Application (Model-View-Controller)" and disable "Configure for HTTPS" and create the project.

Edit the **launchSettings.json** file (underneath Properties) and add the following item:

```
"iisSettings": {
  ...
  "iis": {
    "applicationUrl": "http://localhost/lachlanbarclaynetcore/",
    "sslPort": 0
  }
  ...
},
"profiles": {
  ...
  "IIS": {
      "commandName": "IIS",
      "launchUrl": "http://localhost/lachlanbarclaynetcore",
      "environmentVariables": {
        "ASPNETCORE_ENVIRONMENT": "Development"
      }
  }
  ...
}
```

Add a new file named app.config with the following contents:

```
<?xml version="1.0" encoding="utf-8"?>
<configuration>

  <connectionStrings configSource="connectionstrings.config">
  </connectionStrings>

</configuration>
```

copy across the **connectionstrings.config** file into the core project. 

Add a reference to the **LachlanBarclayNetDb** project.

Open the **SitemapController.cs** file and have a look. As you can see, this controller generates an XML sitemap file which is google friendly. We are going to move this file into the asp net core project.

## Moving the Controller

* Copy the **SitemapController.cs** class into the core project
* Copy the **View/Sitemap/index.cshtml** file into the core project

Run the project and visit the Url:

[http://localhost/lachlanbarclaynetcore/sitemap.xml](http://localhost/lachlanbarclaynetcore/sitemap.xml)

You should see the Sitemap.xml generated, but from the new dotnet core project!

We can now setup a reverse proxy from the dotnet framework project and delete the old framework code. 

## Setting up the reverse proxy

We are going to setup a reverse proxy so that requests to the **Sitemap.xml** URL uses the dotnet-core code behind the scenes. There are many different ways to do this, but for this example we will use IIS. 
 
First, delete the **SitemapController.cs** file, and also the **View/Sitemap** folder. 

Then open your **web.config** file and add the following section:

```
  <system.webServer>
    ...
    <handlers>
      <remove name="ExtensionlessUrlHandler-Integrated-4.0" />
      <remove name="OPTIONSVerbHandler" />
      <remove name="TRACEVerbHandler" />
      <add name="ExtensionlessUrlHandler-Integrated-4.0" 
           path="*." 
           verb="*" 
           type="System.Web.Handlers.TransferRequestHandler" 
           preCondition="integratedMode,runtimeVersionv4.0" />
    </handlers>
    <rewrite>
      <rules>
        <rule name="ReverseProxyInboundRule1" stopProcessing="true">
          <match url="sitemap.xml" />
          <action type="Rewrite" url="http://localhost/lachlanbarclaynetcore/sitemap.xml" />
        </rule>
      </rules>
    </rewrite>
  </handlers>
```

This will redirect all requests to the framework application to the core application. You can now open this URL:

Compile and run the project and visit the Url:

[http://localhost/lachlanbarclaynet/sitemap.xml](http://localhost/lachlanbarclaynet/sitemap.xml)

And behind the scenes it will be executing the core project! Don't believe me? Go ahead and delete the controller and view from the *Framework* project:

* Delete the **SitemapController.cs** class from the framework project
* Delete the **View/Sitemap** folder from the framework project

And try the URL again. It should continue to work.

Now make a minor change to the core project, perhaps add this line:

```
ViewModel.Urls.Add(new SitemapUrl { Url = "testing" });
```

and re-run it, and you should see the extra URL appearing in the sitemap.xml.
