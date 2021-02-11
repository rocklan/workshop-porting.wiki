As we continue to build our hybrid framework + core application, we might enter the situation where we need the user to remain logged on when accessing both parts of the application. This can be done by sharing the authentication cookie. 

## Checking the config

Switch to the `session` branch. Open the `web.config` file in framework and `appsettings.json` in core, and make sure that **AuthCookieName** and **SessionCookieName** are both set to the same values. Then set the **DataProtectionDir** value to a local directory and do it in **both** files.

## Sharing Authentication keys for SSO

Now open this url:

[http://localhost/lachlanbarclaynetcore/admin/login](http://localhost/lachlanbarclaynetcore/admin/login)

and enter "john/john" to log in. You can then switch back to the framework application and see that your username is displayed in the title bar. If you log out of the core application you'll see that reflected in the framework app too.

To set this up it's documented in an article titled [share-authentication-cookies-without-aspnet-core-identity](https://docs.microsoft.com/en-us/aspnet/core/security/cookie-sharing?view=aspnetcore-3.1#share-authentication-cookies-without-aspnet-core-identity).

However we have another problem. How to we ensure that session data is shared between the two completely separate apps?

## Passing through the session cookie

Open the framework application and click on the title of a post, and then click on the "Contact" page. Notice that the blog post that you last viewed is displayed on this page. This is done by putting some data into the session object like so:

```c#
Session["last-viewed"] = new SessionData { LastRead = DateTime.Now, LastTitle = postToView.PostTitle };
```

we can pull the same object out of the session collection like so:

```c#
ViewBag.lastviewed = (SessionData)Session["last-viewed"];
```

What we would like to do is access this Session object from our dotnet core application. 

There are many different ways you could approach this. You could:

* Add wrapper API around the session object to the framework app
* Use a common database for storing session data
* Use a technology agnostic session provider like Redis

Let's investigate using a wrapper API so that we have minimal code changes to make. 

## Wrapper API

An alternative would be to just add a "get" and "set" api wrapper around the session object. We can then call this API from our core application.

First off, we need to add the `[Serializable]` attribute to the `SessionData` class:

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
        var data = System.Web.HttpContext.Current.Session[key];
        return Json(data, JsonRequestBehavior.AllowGet);
    }
}
```

Recompile your app and click on a post. Now open the following url:

[https://localhost/LachlanBarclayNet/session/get?key=last-viewed](https://localhost/LachlanBarclayNet/session/get?key=last-viewed)

You should be able to see your SessionData object as JSON. Notice that if you hit the same URL from a different browser (or just in incognito mode) no data is returned. This is because the Session object is unique based on the session cookie.

**Caution!!**

This is a security hole. If you're storing any sensitive data like customer's email address in the session, then this means anyone will be able to access it! There are many ways to lock down this API, but for the moment let's just add some code so that it only be called by providing an api key:

```c#
[Route("session/get")]
public object SessionApiGet(string key)
{
    if (!"secret".Equals(Request.Headers["X-Api-Key"]))
        return new HttpStatusCodeResult(403, "Forbidden");
```

An alternative could be to lock it down via IP address, or only allow local request, or go full-bore with oAuth2 :)

## Calling it from dotnet core

Now that we have a lovely little API for retrieving session data, let's call it from our dotnet core application. Add the following to your `Startup.cs`:

```c#
services.AddHttpClient("lachlanbarclaynet", c =>
{
    c.BaseAddress = new Uri("http://localhost/LachlanBarclayNet/");
    c.DefaultRequestHeaders.Add("Accept", "application/json");
    c.DefaultRequestHeaders.Add("User-Agent", "LachlanBarclayNetCore");
    c.DefaultRequestHeaders.Add("X-Api-Key", "secret");
});
```

Now open the `ContactController.cs` file and add the following constructor:

```c#
private readonly IHttpClientFactory _httpClientFactory;
private readonly AppSettings _appSettings;

public ContactController(IHttpClientFactory httpClientFactory, AppSettings appSettings)
{
    _httpClientFactory = httpClientFactory;
    _appSettings = appSettings;
}
```

And add a new function to call the api:

```c#
private async Task<SessionData> GetSessionData(string key)
{
    var sessionCookie = Request.Cookies[_appSettings.SessionCookieName];

    var httpClient = _httpClientFactory.CreateClient("lachlanbarclaynet");
    httpClient.DefaultRequestHeaders.Add("cookie", _appSettings.SessionCookieName + "=" + sessionCookie);

    var response = await httpClient.GetAsync($"session/get?key={key}&cookie={sessionCookie}");
    response.EnsureSuccessStatusCode();

    string sessiondatajson = await response.Content.ReadAsStringAsync();
    return Newtonsoft.Json.JsonConvert.DeserializeObject<SessionData>(sessiondatajson);
}
```

If you look carefully you can see that we are fetching the session cookie and passing it through. An alternative is to use dotnet core's [header propagation middleware](https://docs.microsoft.com/en-us/aspnet/core/fundamentals/http-requests?view=aspnetcore-3.1#header-propagation-middleware) however I couldn't get it to work. 

Now, call the `GetSessionData` function from the Index method:

```c#
[Route("contact")]
public async Task<ActionResult> Index()
{
    ViewBag.lastviewed = await GetSessionData("last-viewed");
    return View();
}
```

(Note that I would recommend moving the `GetSessionData` function out into it's own class, maybe named LachlanBarclayClient).

Now display this data on the `contact/index.cshtml` page:

```asp.net
@if (ViewBag.lastviewed != null)
{
    LachlanBarclayNet.Controllers.SessionData sd = (LachlanBarclayNet.Controllers.SessionData)ViewBag.lastviewed;
    <p>You might want to mention: @sd.LastTitle which you read on @sd.LastRead</p>
}
```

Now recompile, open a post on the framework app, and open the contact page on the dotnet core app. Hopefully you should see the last viewed post title appear. 

Adding a "setter" method for the session should be quite trivial, and I will leave this as an exercise for the reader :)

