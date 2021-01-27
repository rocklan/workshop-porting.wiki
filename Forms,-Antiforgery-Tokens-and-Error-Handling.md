Let's now convert an MVC forms page to Dotnet Core.

## Contact Us

Open the Contact Us page:

[http://localhost/lachlanbarclaynet/contact](http://localhost/lachlanbarclaynet/contact)

and try to submit a message. Once you have passed the validation, it should insert an entry into the Contact database table.

Open `Views/Contact/Index.cshtml` page and remove the following line:

```asp.net
@Html.AntiForgeryToken()
```

Refresh and try to submit a message. You should get an error as the anti-forgery token isn't being supplied. This is a [very important security measure](https://docs.microsoft.com/en-us/aspnet/core/security/anti-request-forgery). Let's move the contact us page into asp net core and make sure that our anti-forgery tokens are still being validated.

## Antiforgery tokens in asp.net core

Start by copying the `ContactController.cs` file into the dotnet core project and change `using System.Web.Mvc;` to `using Microsoft.AspNetCore.Mvc;`.

Copy across the `Views/Contact/Index.cshtml` page and change the Custom Tool (in properties) to nothing. Recompile and run, and visit this url:

[http://localhost/lachlanbarclaynetcore/contact](http://localhost/lachlanbarclaynetcore/contact)

and submit a message. Now as before, remove the anti forgery token and try to submit a message.

It works!

What's going on here?

In asp.net core, the anti forgery token is automatically inserted into the form for you! You can even take it one step further and automatically enable anti forgery validation upon all post methods. Inside your `Startup.cs` class, add the following:

```c#
public void ConfigureServices(IServiceCollection services)
{
  ...
  services.AddControllersWithViews(opt => {
    opt.Filters.Add(new AutoValidateAntiforgeryTokenAttribute());
  }).AddRazorRuntimeCompilation();
```

You can now remove the `[ValidateAntiForgeryToken]` as it is done automatically. You can try this yourself by opening the contact us page and deleting the `__RequestVerificationToken` hidden input field from the HTML using your browsers developer tools, and submitting the form.

## Global error handling

Previously in ASP.NET Framework we would need to add a global error handler in our `global.asax` file. 

The good news is that in asp.net core this is much easier. In fact if you look at `Startup.cs` you'll see the following:

```c#
if (env.IsDevelopment())
{
    app.UseDeveloperExceptionPage();
}
else
{
    app.UseExceptionHandler("/Home/Error");
}
```

This section shows that when running development mode, all errors are displayed back to the user. When running in production, it will use an exception handler, and redirect the user to the /home/error screen. 

If you are looking at porting your global exception handling code then the simplest way to do this is to add some code to the `HomeController.cs/Error` method. Open up the class and add the following:

```c#
public IActionResult Error()
{
    var exceptionHandlerPathFeature = HttpContext.Features.Get<IExceptionHandlerPathFeature>();

    var exception = exceptionHandlerPathFeature?.Error;

    if (exception != null)
    {
        // Log this exception to disk or database or just post a notification somewhere
        Debug.WriteLine(exception.ToString());
    }

    return View(new ErrorViewModel { RequestId = Activity.Current?.Id ?? HttpContext.TraceIdentifier });
}
```

To test the exception handling, we need to run the application in production mode, and attach the debugger. In order to do this, we need to change the environment variable **ASPNETCORE_ENVIRONMENT** to something other than **Development**. So right click on the lachlanbarclaynetcore project and choose **Properties**. Select the "Debug" tab and edit the "ASPNETCORE_ENVIRONMENT" environment variable to the value of "Production". (All this is doing is changing the value in **launchSettings.json**, which updates the environment variable value in the web.config file, which is generated at run time by visual studio). 

To test our global error handler, let's break something. How about referencing a non-existant database table? Open up the `Contact.cs` file and change the table attribute value:

```c#
    [Table("InvalidName")]
    public class Contact
    {
```

This is telling EFCore to insert entries into the **dbo.InvalidName** table, which obviously doesn't exist.

Now put a breakpoint at the Debug.WriteLine statement in your error handler, and hit F5 to compile and run and debug your application.

You should notice that your exception has been caught, and logged to the Output window. Except if you look carefully... it has been logged twice!

This is because by default the `UseExceptionHandler` call logs uncaught exceptions. We can change this behaviour by editing the `Program.cs` and changing the logging at startup:

```c#
public static IHostBuilder CreateHostBuilder(string[] args) =>
    Host.CreateDefaultBuilder(args)
            .ConfigureLogging(logging =>
            {
                logging.ClearProviders();
            })
        .ConfigureWebHostDefaults(webBuilder =>
        {
            webBuilder.UseStartup<Startup>();
        });
}
```

At some stage you'll have to read up on [Logging in asp.net core](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/logging/?view=aspnetcore-3.1). 

Now remember change back the `Contact.cs` table name:

```c#
    [Table("Contact")]
    public class Contact
    {
```