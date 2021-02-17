In part one of this workshop, we are going to create a new dot net standard project and start using Entity Framework Core. We are doing this so that in the future when we create the new asp.net core web application we can reference this project, instead of having to convert all of our application code to dotnet core in one go.

Start by opening up the `workshop-porting` repository and opening the `master` branch.

### Creating the EntityFrameworkCore project

Create the new Dot Net Standard Project, name it LachlanBarclayNetDb:

```PowerShell
dotnet new classlib --name LachlanBarclayNetDb --framework netstandard2.0
```

Add microsoft.entityframeworkcore.sqlserver nuget package: (v 3.1.x )

```PowerShell
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		

Install the Entity Framework Core tools:

```PowerShell
dotnet tool install --global dotnet-ef
```

Update to the latest version:
```PowerShell
dotnet tool update --global dotnet-ef
```

Reverse engineer your DB context using the [scaffolding tool](https://docs.microsoft.com/en-us/ef/core/managing-schemas/scaffolding?tabs=dotnet-core-cli), by running the following command:

```PowerShell
dotnet ef dbcontext scaffold "data source=localhost;initial catalog=lachlanbarclaynet2;user id=lachlanbarclaynetuser;password=lachlanbarclaynetpassword;MultipleActiveResultSets=True;App=LbNet" Microsoft.EntityFrameworkCore.SqlServer --context-dir db/context --output-dir db/entity --data-annotations
```

Uh oh. The project needs to be a Core project, not a standard project! (Sigh). So, create a new aspnetcore 3.1 project:

```PowerShell
dotnet new console --name dummy --framework netcoreapp3.1
```

Add the necessary nuget packages:

```PowerShell
cd dummy
dotnet add package Microsoft.EntityFrameworkCore.Design --version 3.1.6
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		
		
Run the scaffolding command:

```PowerShell
dotnet ef dbcontext scaffold "data source=localhost;initial catalog=lachlanbarclaynet2;integrated security=true;MultipleActiveResultSets=True" Microsoft.EntityFrameworkCore.SqlServer --context-dir db/context --output-dir db/entity --data-annotations
```

You should now see your EntityFrameworkCore context + entities in the `db/context` and `db/entity` directories. 

Now copy these files into your dotnetstandard project:

```PowerShell
move db ..\LachlanBarclayNetDb
```

and you can delete this dummy net core project:

```PowerShell
cd ..
rmdir dummy /s
```

Now within visual studio, add the newly created project. Right click on the solution and choose `Add Existing Project` and then select the new `LachlanBarclayNetDb.csproj` file.

The generated classes are in the `dummy` namespace (you can override the namespace used in the command line, but only for dotnet 5!). So let's do a search and replace and fix up the namespace. Go to `Edit -> Find and replace -> Replace In Files`.

Enter:

`dummy.db.[context|entity]` as the **find** text
`LachlanBarclayNet.DAO.Standard` as the **Replace** text
check "Use Regular Expressions"
Look in -> Current Project
File Types: *.cs 

and hit "ok".


### Using EntityFrameworkCore 

Add a project reference to the **LachlanBarclayNetDb** project

Add the **microsoft.entityframeworkcore.sqlserver** nuget package to the LachlanBarclayNet framework project. (Why? In theory you don't need to do this but you do, it doesn't resolve the runtime DLLs properly)

```PowerShell
dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		

Add the following code to the lachlanbarclaynet2Context class:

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

### Running the app

Try running the app. You'll get this error:

```
The type 'System.Object' is defined in an assembly that is not referenced. You must add a reference to assembly 'netstandard, Version=2.0.0.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51'.
```

so you need to add a refernnce to the netstandard dll in your web.config:

```xml
<system.web>
  <compilation debug="true" targetFramework="4.7.1" >
    <assemblies>
      <add assembly="netstandard, Version=2.0.0.0, Culture=neutral, 
            PublicKeyToken=cc7b13ffcd2ddd51"/>
    </assemblies>
  ...
```

It should load this time! 

This is cool. You now have your full-framework application using the DotNetStandard Db project! This project can be referenced by the DotNetCore project. 

Notice that we didn't have to modify any code outside of our **PostDAO** class. This is a very powerful technique that can be used to very slowly and incrementally move our code to dotnet core instead of having to re-write larger sections. 

Once we have moved over **all** of the code to use EFCore we can then drop Entity Framework, and we have a bunch of code ready-to-use for our new Dotnet Core project.

We are 10% of the way there!


