Checkout the `web` branch.

Have a look at the file `SitemapController.cs` in the framework project. As you can see, this page generates a google-friendly sitemap. Try viewing the sitemap yourself by opening this URL:

[http://localhost/lachlanbarclaynet/sitemap.xml](http://localhost/lachlanbarclaynet/sitemap.xml)

We are going to move this logic into a new dotnet core project.


## Create the dotnet core project

Right click on the solution and choose "Add new project". 

Choose "ASP.NET Core Web Application" and name it **LachlanBarclayNetCore**. 

Select "Web Application (Model-View-Controller)", and choose the following options:

* disable the "Configure for HTTPS" 
* enable the "Enable Razor runtime compilation"

then create the project. Right click the project and choose "Set as startup project". 

Now compile and run and make sure you get the default splash page. 

## Using IIS

We wish to run this application inside IIS, so let's edit the **properties\launchSettings.json** file and add the following items:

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

Next to the "Run" icon in the toolbar (it looks like a green arrow), select "IIS" from the dropdown.

Now hit F5 and make sure your application runs under IIS ok. 

## Moving the Sitemap Controller

Now for the fun part! Copy the **SitemapController.cs** class into the core project. You should notice that there are a few changes needed to get your controller working in dotnet core. We need to make two changes:

Change **using System.Web.Mvc;** to:

```c#
using Microsoft.AspNetCore.Mvc;
```

Plus we need to change the **OutputCache** attribute to: 

```c#
[ResponseCache(Duration = 3600, VaryByQueryKeys = new[] { "none" })]
```

The code should compile now. However we have a few runtime issues to take care of. 

We need to copy across the `Views/Sitemap` folder as well, so go ahead and do that. You will need to change two settings for the `Sitemap\Index.cshtml` file too. Right click on the file and choose "Properties", and change:

* **Build Action** to **Content**
* **Custom Tool** to an empty string (instead of **RazorGenerator**)

### Database connection and Configuration

We also need to add our DB connection string. Add a new file named `app.config` to the **root** of the dotnet core project, by doing this:

* Right click on the project **lachlanbarclaynetcore**
* Choose "Add New Item"
* Select "Web Configuration File"
* Give it the name `app.config` (**Not web.config!!**)

add the following contents:

```xml
  <?xml version="1.0" encoding="utf-8"?>
  <configuration>

    <connectionStrings configSource="connectionstrings.config">
    </connectionStrings>

  </configuration>
```

Now copy across the `connectionstrings.config` file from the framework project to your code project. (Alternative you could setup a post-build task to copy the file from the framework project to the core project). Compile the code and make sure that this file:

`lachlanbarclaynetcore\bin\Debug\netcoreapp3.1\lachlanbarclaynetcore.dll.config`

has the contents from your `app.config` file. 


### Response caching

You can either delete the `OutputCache` attribute from the controller and move to the next section or add response caching to your project. To use response caching, we need to tell dotnet core that we need it enabled. In `Startup.ConfigureServices`, add the Response Caching Middleware to the service collection:

```c#
  public void ConfigureServices(IServiceCollection services)
  {
    services.AddResponseCaching();
    services.AddControllersWithViews();
  }
```

plus you will also need to enable it:

```c#
  public void Configure(IApplicationBuilder app, IWebHostEnvironment env)
  {
     ...
     app.UseRouting();
     app.UseResponseCaching();
     ...
  }
```

And that's it! Your code should now compile and run, give it a shot and open the sitemap xml:

[http://localhost/lachlanbarclaynetcore/sitemap.xml](http://localhost/lachlanbarclaynetcore/sitemap.xml)


### Configuration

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
