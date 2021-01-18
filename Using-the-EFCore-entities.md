Once we've completed step 1 (Moving to EFCore), we are now using the EfCore Context for some of our DB Work. This is great, but we also want to be using the entities so that we can eventually drop all of the old EntityFramework code. 

Open up the `db` branch and let's start changing our code to use the new entities.

## Using the new Post object

Open the PostDAO.cs file and change the PostSearch to the following:

```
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