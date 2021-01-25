Open the `mvc` branch.

## Bundling and minifying 

Open the `Classes\App_Start\BundleConfig.cs` file in the full-framework project. 

Within this file you can see that we have two bundles. The JS bundle consists of these files:

```
Scripts/jquery-3.4.1.js 
Scripts/bootstrap.js
Scripts/highlight.pack.js
Scripts/site.js
```

Move these files into the dotnetcore project by creating a `wwwroot\Scripts` folder and dragging them across. 

Then do the CSS files by making a folder named `wwwroot\Content` and copying these files:

```
Content/bootstrap.css
Content/highlightjs-default.css
Content/solarized_dark.css
Content/site.css
```

We now need to configure our dotnet core project to bundle and minify these files at compile-time. Note that this is different to framework which does it at runtime. 

First off add the `BuildBundlerMinifier` nuget package:

```PowerShell
dotnet add package BuildBundlerMinifier
```

And add a new file named `bundleconfig.json` in the core project root directory, with the following contents:

```json
[
  {
    "outputFileName": "wwwroot/Scripts/sitebundle.min.js",
    "inputFiles": [
      "wwwroot/Scripts/jquery-3.4.1.js",
      "wwwroot/Scripts/bootstrap.js",
      "wwwroot/Scripts/highlight.pack.js",
      "wwwroot/Scripts/site.js"
    ],
    "minify": {
      "enabled": true,
      "renameLocals": true
    },
    "sourceMap": false
  },
  {
    "outputFileName": "wwwroot/Content/sitebundle.min.css",
    "inputFiles": [
      "wwwroot/Content/bootstrap.css",
      "wwwroot/Content/highlightjs-default.css",
      "wwwroot/Content/solarized_dark.css",
      "wwwroot/Content/site.css"
    ]
  }
]
```

Compile the project and you will see it create the bundled output files.

## Including the bundles on your page

Open the `Views/Shared/_Layout.cshtml` file and replace the two `<link>` tags with the following:

```asp.net
    <environment include="Development">
        <link rel="stylesheet" href="~/Content/bootstrap.css" />
        <link rel="stylesheet" href="~/Content/highlightjs-default.css" />
        <link rel="stylesheet" href="~/Content/solarized_dark.css" />
        <link rel="stylesheet" href="~/Content/site.css" />
    </environment>
    <environment exclude="Development">
        <link rel="stylesheet" href="~/Content/sitebundle.min.css" asp-append-version="true" />
    </environment>
```

Then replace the three `<script>` tags (at the bottom of the file) with the following:

```xml
   <environment include="Development">
        <script src="~/Scripts/jquery-3.4.1.js"></script>
        <script src="~/Scripts/bootstrap.js"></script>
        <script src="~/Scripts/highlight.pack.js"></script>
        <script src="~/Scripts/site.js"></script>
   </environment>
   <environment exclude="Development">
        <script src="~/Scripts/sitebundle.min.js" asp-append-version="true" ></script>
   </environment>
```

Refresh your page and you should see the JS+CSS files being included on the page. 

To run your app in production mode, remove this line from your web.config:

```xml
<environmentVariable name="ASPNETCORE_ENVIRONMENT" value="Development" />
```

Now refresh the page and you will see your links change from the raw source into the bundled versions. 

### Html extensions in dotnet core

You may have noticed that we have a small problem. We have to specify the individual files in the bundle in two places - one in the JSON config file, and another within the CSHTML page. This is less than ideal. To solve this problem we can build a HTML Helper. Create a new file named HtmlExtensions.cs and put the following:

```c#
using System;
using System.Collections.Generic;
using System.IO;
using System.Text;

using Microsoft.AspNetCore.Html;
using Microsoft.AspNetCore.Mvc.Rendering;

using Newtonsoft.Json.Linq;

namespace lachlanbarclaynetcore.Extensions
{
    public static class HtmlExtensions
    {
        public static string AppBaseUrl = "lachlanbarclaynetcore";

        public static HtmlString ScriptBundles(this IHtmlHelper helper, string bundleName)
        {
            var includes = new StringBuilder();
            var finalPaths = GetFinalPaths(bundleName);
            
            foreach (var path in finalPaths)
                includes.AppendLine($"<script src='{path}'></script>");

            return new HtmlString(includes.ToString());
        }

        public static HtmlString StyleBundles(this IHtmlHelper helper, string bundleName)
        {
            var includes = new StringBuilder();
            var finalPaths = GetFinalPaths(bundleName);

            foreach (var path in finalPaths)
                includes.AppendLine($"<link rel='stylesheet' href='{path}' />");

            return new HtmlString(includes.ToString());
        }

        private static IEnumerable<string> GetFinalPaths(string bundleName)
        {
            string bundleFile = Path.Combine(Environment.CurrentDirectory, "bundleconfig.json");
            string json = File.ReadAllText(bundleFile);
            dynamic bundles = JArray.Parse(json);

            List<string> paths = new List<string>();

            for (int i = 0; i < bundles.Count; i++)
                if (bundles[i].outputFileName == bundleName.Replace("~", "wwwroot"))
                    for (int j = 0; j < bundles[i].inputFiles.Count; j++)
                        paths.Add(bundles[i].inputFiles[j].Replace("wwwroot", AppBaseUrl));

            return paths;
        }
    }
}

```

Then open your `_ViewImports.cshtml` file and change your includes to look like this:

```asp.net

    <environment include="Development">
        @Html.StyleBundles("~/Content/sitebundle.min.css")
    </environment>
    <environment exclude="Development">
        <link rel="stylesheet" href="~/Content/sitebundle.min.css" asp-append-version="true" />
    </environment>

    ...

    <environment include="Development">
        @Html.ScriptBundles("~/Scripts/sitebundle.min.js")
    </environment>
    <environment exclude="Development">
        <script src="~/Scripts/sitebundle.min.js" asp-append-version="true" ></script>
    </environment>

```

This is much nicer. We only have to maintain the list of files in the bundle in one location. 

In DotnetCore land, it seems like they are dropping support for HtmlHelpers, in favour of tag helpers. This is fine, except we need to port our existing dotnet framework helpers to dotnet core! Without re-writing them as tag helpers, it is definitely possible to port your HTML Helpers. Let's have a look at some of our existing helpers.

## Moving the rest of the HTML Helpers

Opening up the `Extensions.cs` file in the framework project you should find six helpers. Shall we try moving them into our core project? Copy and paste them in. The first thing that you will notice is that the `HtmlHelper` class isn't found. You'll need to change them all to `IHtmlHelper`. 

The next step will be to add all of the missing namespaces:

```c#
using LachlanBarclayNet.DAO;
using LachlanBarclayNet.DAO.Standard;
using Microsoft.Extensions.Caching.Memory;
using Newtonsoft.Json.Linq;
```

we're now only left with 2 problems. The first is the **VirtualPathUtility** class. There are [many](https://stackoverflow.com/questions/30755827/getting-absolute-urls-using-asp-net-core) [solutions](https://stackoverflow.com/questions/2452931/what-is-the-equivalent-to-page-resolveurl-in-asp-net-mvc) to this problem, but we are going to take the quickest and the easiest! Just use the **AppBaseUrl** variable that we defined earlier:

```c#
string resolvedUrl = AppBaseUrl + "/" + post.FriendlyUrl;
```

We also need to change our usage of the **MemoryCache** object. Change the function to this:

```c#
 private static HtmlString GetHtmlForPostsCached(IHtmlHelper htmlHelper, int PostTypeID)
        {
            string key = $"SideBar.{PostTypeID}";

            var myCache = new MemoryCache(new MemoryCacheOptions());

            return myCache.GetOrCreate(key, entry =>
            {
                entry.SlidingExpiration = TimeSpan.FromSeconds(3);

                PostDAO postDao = new PostDAO();

                var sidebarPosts = postDao.GetPostsForSideBar(PostTypeID);

                string rawHtml = GetHtmlForPosts(htmlHelper, sidebarPosts);

                return new HtmlString(rawHtml);
            });
        }
```

As you can see, the usage of the MemoryCache object is quite different in dotnet core. Using the `GetOrCreate` method is simpler, easier to read and thread-safe.

You'll notice that in these methods I have deliberately avoided any dependency injection, to help keep things simple. However if you do need to access a service from inside your HTML Helper you can use the following code:

```c#
MyService myservice = (IMyService)helper.ViewContext.HttpContext.RequestServices.GetService(typeof(IMyService));
```

## Using the HTML Helpers

Open the `Home/Index.cshtml` file and add the following line:

```asp.net
@Html.TechArchive(1);
```

Compile and run the application and you should see a list of posts on the home page. 

## Replacing the master layout page

Now that we have our HtmlHelpers moved, let's replace the main template page. Copy contents of the `Views/Shared/_Layout.cshtml` page from the framework app and into the dotnetcore app. Update the bundling code with what we did before (see above). Hit refresh, and you should have the main template loading! 


Copy and paste 
