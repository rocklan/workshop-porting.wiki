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