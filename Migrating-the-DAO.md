== Creating the EntityFrameworkCore project

- create the new Dot Net Standard Project, name it LachlanBarclayNetDb:

```
dotnet new classlib --name LachlanBarclayNetDb
```

- add microsoft.entityframeworkcore.sqlserver nuget package: (v 3.1.x )

```
    dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		

- reverse engineer your DB context using the [scaffolding tool](https://docs.microsoft.com/en-us/ef/core/managing-schemas/scaffolding?tabs=dotnet-core-cli), by running the following command:

```
dotnet ef dbcontext scaffold "data source=localhost;initial catalog=lachlanbarclaynet2;user id=lachlanbarclaynetuser;password=lachlanbarclaynetpassword;MultipleActiveResultSets=True;App=LbNet" Microsoft.EntityFrameworkCore.SqlServer --context-dir db/context --output-dir db/entity --data-annotations
```

Uh oh. The project needs to be a Core project, not a standard project! (Sigh). So:

- create new aspnetcore 3.1 project:

```
dotnet new console --name dummy
```

- add the necessary nuget packages:

```
    cd dummy
    dotnet add package Microsoft.EntityFrameworkCore.Design --version 3.1.6
    dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		
		
- Run the scaffolding command:

```
    dotnet ef dbcontext scaffold "data source=localhost;initial catalog=lachlanbarclaynet2;user id=lachlanbarclaynetuser;password=lachlanbarclaynetpassword;MultipleActiveResultSets=True;App=LbNet" Microsoft.EntityFrameworkCore.SqlServer --context-dir db/context --output-dir db/entity --data-annotations
```

You should now see your EntityFrameworkCore context + entities. Copy these into your standard project and fix the namespaces.

- Delete the dummy project


== Using EntityFrameworkCore 

- Add a project reference to the *LachlanBarclayNetDb* project

- Add the *microsoft.entityframeworkcore.sqlserver* nuget package to the LachlanBarclayNet project. (In theory you don't need to do this but you do, it doesn't resolve the runtime DLLs properly)

```
    dotnet add package Microsoft.EntityFrameworkCore.SqlServer --version 3.1.11
```		

- Add the following constructor to the lachlanbarclaynet2Context class:

```
    public lachlanbarclaynet2Context(string connectionString) : base(GetOptions(connectionString))
    {
    }

    private static DbContextOptions GetOptions(string connectionString)
    {
        return SqlServerDbContextOptionsExtensions.UseSqlServer(new DbContextOptionsBuilder(), connectionString).Options;
    }
````

- Change the *PostDAO* GetAll() 

```
public List<Post> GetAll()
        {
            using (lachlanbarclaynet2Context context = new lachlanbarclaynet2Context(
                ConfigurationManager.ConnectionStrings["LbNet"].ConnectionString))
            {
                return context
                    .Post
                    .OrderByDescending(x => x.PostDate)
                    .ToList()
                    .Select(x => new Post
                    {
                        PostDescription = x.PostDescription,
                        PostDate = x.PostDate,
                        PostText = x.PostText,
                        PostTypeID = x.PostTypeId,
                        PostTitle = x.PostTitle,
                        PostID = x.PostId,
                        PostUrl = x.PostUrl,
                        Published = x.Published ?? false
                    })
                    .ToList();
            }
        }
```

- Run the app!

- If you get this error:
```
The type 'System.Object' is defined in an assembly that is not referenced. You must add a reference to assembly 'netstandard, Version=2.0.0.0, Culture=neutral, PublicKeyToken=cc7b13ffcd2ddd51'.
```

you need to add this to your web.config:

```
<system.web>
  <compilation debug="true" targetFramework="4.7.1" >
    <assemblies>
      <add assembly="netstandard, Version=2.0.0.0, Culture=neutral, 
            PublicKeyToken=cc7b13ffcd2ddd51"/>
    </assemblies>
```

