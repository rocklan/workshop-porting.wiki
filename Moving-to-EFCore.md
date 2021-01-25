In part one of this workshop, we are going to create a new dot net standard project and start using Entity Framework Core. We are doing this so that in the future when we create the new asp.net core web application we can reference this project, instead of having to convert all of our application code to dotnet core in one go.

Start by opening up the `workshop-porting` repository and opening the `master` branch.


### Creating the EntityFrameworkCore project

- create the new Dot Net Standard Project, name it LachlanBarclayNetDb:

```PowerShell
dotnet new classlib --name LachlanBarclayNetDb
```

- add microsoft.entityframeworkcore.sqlserver nuget package: (v 3.1.x )

```PowerShell
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		

- reverse engineer your DB context using the [scaffolding tool](https://docs.microsoft.com/en-us/ef/core/managing-schemas/scaffolding?tabs=dotnet-core-cli), by running the following command:

```PowerShell
dotnet ef dbcontext scaffold "data source=localhost;initial catalog=lachlanbarclaynet2;user id=lachlanbarclaynetuser;password=lachlanbarclaynetpassword;MultipleActiveResultSets=True;App=LbNet" Microsoft.EntityFrameworkCore.SqlServer --context-dir db/context --output-dir db/entity --data-annotations
```

Uh oh. The project needs to be a Core project, not a standard project! (Sigh). So:

- create new aspnetcore 3.1 project:

```PowerShell
dotnet new console --name dummy
```

- add the necessary nuget packages:

```PowerShell
cd dummy
dotnet add package Microsoft.EntityFrameworkCore.Design --version 3.1.6
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		
		
- Run the scaffolding command:

```PowerShell
dotnet ef dbcontext scaffold "data source=localhost;initial catalog=lachlanbarclaynet2;user id=lachlanbarclaynetuser;password=lachlanbarclaynetpassword;MultipleActiveResultSets=True;App=LbNet" Microsoft.EntityFrameworkCore.SqlServer --context-dir db/context --output-dir db/entity --data-annotations
```

You should now see your EntityFrameworkCore context + entities. 

Now copy these into your standard project, fix the namespaces and delete the dummy project. 

### Using EntityFrameworkCore 

- Add a project reference to the **LachlanBarclayNetDb** project

- Add the **microsoft.entityframeworkcore.sqlserver** nuget package to the LachlanBarclayNet project. (In theory you don't need to do this but you do, it doesn't resolve the runtime DLLs properly)

```PowerShell
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		

- Add the following code to the lachlanbarclaynet2Context class:

```c#
public lachlanbarclaynet2Context(string connectionString) : base(GetOptions(connectionString))
{
}

private static DbContextOptions GetOptions(string connectionString)
{
    return SqlServerDbContextOptionsExtensions.UseSqlServer(new DbContextOptionsBuilder(), connectionString).Options;
}
````

Add the following method to the *PostDAO* class:

```c#
private Post MapPost(LachlanBarclayNet.DAO.Standard.Post p)
{
    return new Post
    {
        PostDescription = p.PostDescription,
        PostDate = p.PostDate,
        PostText = p.PostText,
        PostTypeID = p.PostTypeId,
        PostTitle = p.PostTitle,
        PostID = p.PostId,
        PostUrl = p.PostUrl,
        Published = p.Published ?? false
    };
}
```

add a **using System.Data.Entity;** line at the top, and modify the PostSearch() method:

```c#
public List<Post> PostSearch(DateTime searchFromDate, string category, int limit)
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
                    .ToList()
                    .Select(x => MapPost(x))
                    .ToList();
            }
        }
```


### Run the app!

If you get this error:

```
The type 'System.Object' is defined in an assembly that is not referenced. You must add a reference to assembly 'netstandard, Version=2.0.0.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51'.
```

you need to add this to your web.config:

```xml
<system.web>
  <compilation debug="true" targetFramework="4.7.1" >
    <assemblies>
      <add assembly="netstandard, Version=2.0.0.0, Culture=neutral, 
            PublicKeyToken=cc7b13ffcd2ddd51"/>
    </assemblies>
```

It should load this time! 

This is cool. You now have your full-framework application using the DotNetStandard Db project! This project can be referenced by the DotNetCore project. 

Notice that we didn't have to modify any code outside of our **PostDAO** class. This is a very powerful technique that can be used to very slowly and incrementally move our code to dotnet core instead of having to re-write larger sections. 

We are 10% of the way there!


