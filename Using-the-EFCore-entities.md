Once we've completed step 1 (Moving to EFCore), we are now using the EfCore Context for some of our DB Work. This is great, but we also want to be using the entities so that we can eventually drop all of the old EntityFramework code. 

Open up the `db` branch and let's start changing our code to use the new entities.

## Using the new Post object

Open the PostDAO.cs file and change the PostSearch to the following:

```c#
public List<LachlanBarclayNet.DAO.Standard.Post> PostSearch(DateTime searchFromDate, string category, int limit)
{
    using (lachlanbarclaynet2Context context = new lachlanbarclaynet2Context(
        ConfigurationManager.ConnectionStrings["LbNet"].ConnectionString))
    {
        return context
            .Post
            .Include(x => x.PostComment)
            .Where(x => x.Published.HasValue && x.Published.Value &&
                        x.PostDate < searchFromDate &&
                        (category == null || x.PostType.PostTypeName == category))
            .OrderByDescending(x => x.PostDate)
            .Take(limit)
            .ToList();
    }
}
```

There's two changes here. The first one is that we are no longer returning a Post object, we are now returning a **LachlanBarclayNet.DAO.Standard.Post** object. The good news is that this means we no longer need to call the **MapPost** function. The bad news is that we've broken the rest of our application, as everywhere else it is expecting the old **Post** object.

So you'll need to change any code that doesn't compile to reference the **LachlanBarclayNet.DAO.Standard.Post** object instead. This should be:

- IPostDAO.cs
- IndexBlogViewModel.cs
- HomeController.cs
- Home/Index.cshtml

If you're lazy, you can change some of those definitions to a **var**, if you know what you're doing :)

So go ahead and make those changes and re-compile and run the application. Everything should continue to work as before. 

### Moving the partial class

Let's keep going and change the **GetAllLivePosts()** function to return the **LachlanBarclayNet.DAO.Standard.Post** object:

```c#
public List<LachlanBarclayNet.DAO.Standard.Post> GetAllLivePosts()
{
    using (lachlanbarclaynet2Context context = new lachlanbarclaynet2Context(
        ConfigurationManager.ConnectionStrings["LbNet"].ConnectionString))
    {
        return context
            .Post
            .Where(x => x.PostDate < DateTime.Now && (x.Published.HasValue && x.Published.Value))
            .OrderByDescending(x => x.PostDate)
            .ToList();
    }
}
```

and update the `IPostDAO` interface too. Hit compile and let's see what happens. You'll probably get an error here:

```c#
   SitemapIndexViewModel ViewModel = new SitemapIndexViewModel
   {
       Urls = posts.Select(x => new SitemapUrl { Url = x.FullUrl }).ToList()
   };
```

But what's going on here? FullUrl isn't a column in the database.. and it doesn't exist in the **Post** entity either. 

If you poke around a bit you can see that there's a `PostExtension` class. If you look carefully you can see it's a **Partial** class. This is a powerful technique that can be used when working with generated code. As the `Post.cs` file is automatically generated, if we were to add some extra code to this file, upon re-generation we would lose the code. So a handy tool is to define it in a separate file. This way you can re-generate the file and keep your extensions.

Partial classes have to be defined in the same assembly. As we now have the Post object defined in a separate project, we can no longer define these extensions in this project. We need to move it into the dotnet standard project. So let's do that and move this extension class into the dotnet standard project. Make sure to fix the namespace too.

You should notice that the **ConfigurationManager** class doesn't exist. This was a library that was built into Framework 4.7, but in dotnet standard it is now inside a nuget package. You'll need to add the `System.Configuration.ConfigurationManager` package. Go ahead and do that.

Here's where the rubber hits the road. Fortunately in dotnet standard, there haven't been any breaking changes to the ConfigurationManager class. All we needed to do was to add the nuget package and everything continued to work as before. However as you port your classes across to the DotNet standard project, you will find many breaking changes between framework 4.7 and dotnet standard 2.0.

Let's run the application, and open the sitemap.xml page:

[https://localhost/LachlanBarclayNet/sitemap.xml](https://localhost/LachlanBarclayNet/sitemap.xml)

You'll probably get this error:

```
Could not load file or assembly 'System.Configuration.ConfigurationManager, Version=5.0.0.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51' or one of its dependencies. The system cannot find the file specified.
```

You'll need to add the `System.Configuration.ConfigurationManager` nuget package to the **full-framework** project. Do this and run it again and it should work.

This is great progress and demonstrates how to start using your new dotnet standard entity classes . Let's move onto step 3 and move all of our DAO logic into the standard project.


