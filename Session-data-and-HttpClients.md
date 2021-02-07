Session data becomes tricky as we might need to share it between our framework and core application. Let's discuss on how it can be accessed from the core application.

## Storing the last viewed post into session

Open the `session` branch, compile and run. Click on a post and then click on the "Contact" page. Notice that the blog post that you last viewed is displayed on this page. This is done by putting some data into the session object like so:

```c#
Session["last-viewed"] = new SessionData { LastRead = DateTime.Now, LastTitle = postToView.PostTitle };
```

we can pull the same object out of the session collection like so:

```c#
ViewBag.lastviewed = (SessionData)Session["last-viewed"];
```

What we would like to do is access this Session object from our dotnet core application

## Adding the wrapper

There's no simple and quick way to be able to directly retrieve the session data from the dotnet framework application. If the session data is stored InProc, then it's practically impossible. If it's stored in Sql Server it's also very difficult.

One alternative could be to store session data within a Redis store, which would be accessible from both framework and core.

An alternative would be to just add a "get" and "set" api wrapper around the session object. We can then call this API from our core application.

First off, add the `[Serializable]` attribute to the `SessionData` class:

```c#
[Serializable]
public class SessionData
{
    public string LastTitle { get; set; }
    public DateTime LastRead { get; set; }
}
```

Second off, add a new controller named `SessionController` with the following contents:

```c#
public class SessionController : Controller
{
    [Route("session/get")]
    public object SessionApiGet(string key)
    {
        var data = Session[key];
        return Json(data, JsonRequestBehavior.AllowGet);
    }
}
```

Recompile your app and click on a post. Now open the following url:

[https://localhost/LachlanBarclayNet/session/get?key=last-viewed](https://localhost/LachlanBarclayNet/session/get?key=last-viewed)

You should now be able to see your SessionData object as JSON

**Caution!!**

This is a massive security hole. If you're storing any sensitive data like customer's email address in the session, then this means anyone will be able to access it! There are many ways to lock down this API, but for the moment let's just add some code so that it only be called from the same machine:

```c#
[Route("session/get")]
public object SessionApiGet(string key)
{
    if (!Request.IsLocal)
        return new HttpStatusCodeResult(403, "Forbidden");
```

An alternative could be to lock it down via IP address, or via a HTTP Header (eg, X-API-Key) or go full-bore with oAuth2 :)

## Calling it from dotnet core

Now that we have a lovely little API for retrieving session data, let's call it from our dotnet core application. Add the following to your `Startup.cs`:

```c#
services.AddHttpClient("lachlanbarclaynet", c =>
{
    c.BaseAddress = new Uri("http://localhost/LachlanBarclayNet/");
    c.DefaultRequestHeaders.Add("Accept", "application/json");
    c.DefaultRequestHeaders.Add("User-Agent", "LachlanBarclayNetCore");
});
```

Now open the `ContactController.cs` file and add the following constructor:

```c#
private readonly IHttpClientFactory _httpClientFactory;

public ContactController(IHttpClientFactory httpClientFactory)
{
    _httpClientFactory = httpClientFactory;
}
```

And let's call our API from dotnet core:

```c#
[Route("contact")]
public async Task<ActionResult> Index()
{
    var httpClient = _httpClientFactory.CreateClient("lachlanbarclaynet");
    var response = await httpClient.GetAsync("session/get?key=last-viewed");
    response.EnsureSuccessStatusCode();
    string sessiondatajson = await response.Content.ReadAsStringAsync();
    ViewBag.lastviewed = Newtonsoft.Json.JsonConvert.DeserializeObject<SessionData>(sessiondatajson);

    return View();
}
```



## Sharing Authentication cookies for SSO

Another problem that we might have is making sure that the user is still logged on when accessing the dotnet core application. One that that you need to be aware of is [Sharing auth cookies](https://docs.microsoft.com/en-us/aspnet/core/security/cookie-sharing?view=aspnetcore-3.1#share-authentication-cookies-without-aspnet-core-identity). It's a monster, but there's everything you need to know on getting the auth part setup.

