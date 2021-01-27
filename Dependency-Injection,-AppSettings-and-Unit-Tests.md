Let's finish porting the site! Let's only a few pages left. Open up the `home` branch.

## Home page and viewing posts

Move across the following functions inside `HomeController.cs`:

```c#
public ActionResult Index();
public ActionResult Search(string category, string from);
public ActionResult ViewPost(int year, int month, string title);
```

You'll need to replace `HttpNotFound` with `NotFound`.  Apart from that, things should move across pretty seamlessly. 

However.. how did you solve the problem of `_postDAO` being instantiated? Did you move it into the constructor? If so, you might have ended up with the following code:

```c#
private readonly ILogger<HomeController> _logger;
private readonly IPostDAO _postDAO;

public HomeController(ILogger<HomeController> logger)
{
    _logger = logger;
    _postDAO = new PostDAO();
}
```

Where is the `ILogger<HomeController>` being instantated?

## Dependency Injection

While we don't want to get side tracked with explaining Dependency Injection ("DI") and Inversion Of Control ("ioc"), so much of asp.net core is based around these topics that it becomes mandatory to understand the basics at some stage. You've probably guessed that Asp.Net is nice enough to create the ILogger automatically for us. But can we get it to create the `PostDAO` object for us automatically, too? How about we change our code to look like this:

```c#
public HomeController(ILogger<HomeController> logger, IPostDAO postDAO)
{
    _logger = logger;
    _postDAO = postDAO;
}
```

Now try running the application. You'll probably get an error:

```
InvalidOperationException: Unable to resolve service for type 'LachlanBarclayNet.DAO.IPostDAO' while attempting to activate 'lachlanbarclaynetcore.Controllers.HomeController'.
```

The problem is that Asp.Net doesn't know how to create an instance of IPostDAO. We need to tell it how to do that. Open up your `Startup.cs` file and add the following:

```c#
public void ConfigureServices(IServiceCollection services)
{
    ...
    services.AddTransient<IPostDAO, PostDAO>();
}
```

Recompile and run, and voila, your _postDAO is now being instantiated automatically! This means that any time any of our code needs a PostDAO object, we can add it to the constructor and we get one for free. Now is probably a good time to read the article on [Dependency injection in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/dependency-injection?view=aspnetcore-3.1).


## Asp.Net configuration

The other item in your toolkit that you definitely want to know about is application configuration. In dotnet **core** world, they have moved on from using web.config XML files. Instead, it's all JSON. You may notice that there is an `appsettings.json` file in your project's directory. Open it up and add the following section:

```json
{
    ...
    "NumberOfPostsOnHomeScreen": "5"
}
```

and add a new class that looks like this:

```c#
public class AppConfig
{
    public int NumberOfPostsOnHomeScreen { get; set; }
}
```

and edit your `Startup.cs` to look like this:

```c#
public void ConfigureServices(IServiceCollection services)
{
    ...
    AppSettings appSettings = new AppSettings();
    Configuration.Bind(appSettings);
    services.AddSingleton(appSettings);
}
```

We can now declare an `AppSettings` object as a dependency to our `HomeController`

```c#
private readonly AppSettings _appSettings;

public HomeController(ILogger<HomeController> logger, IPostDAO postDAO, AppSettings appSettings)
{
    ...
    _appSettings = appSettings;
}
```

and we now have a nice AppSettings object populated and ready to read. 

This is the preferred method over using the `ConfigurationManager` class. You can read more on the [Configuration in ASP.NET Core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/configuration/?view=aspnetcore-3.1) page. 

## Unit Tests

