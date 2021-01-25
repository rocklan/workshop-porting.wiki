## Moving PostDAO into dotnet standard project

Open the `dbentities` branch.

You can see that the PostDAO class has been fixed up to only reference the new entities. We can now move this class into our standard project, so go ahead and move it. After moving it you can see that it implements the IPostDAO interface, so you'll need to move that too. 

You should get an error on the `Include` lines:

```c#
    return context
        .Post
        .Include(x => x.PostComment)
```

if you move your cursor over to that line and click the lightbulb icon (or hit control and period), it will prompt you to insert the following line:

```c#
using Microsoft.EntityFrameworkCore;
```

This is because the `Include` method is an extension method inside the `Microsoft.EntityFrameworkCore` namespace. Adding the using statement makes this method available.

Compile the code and run your app - everything should continue to work as normal.

## Removing the old framework code

The only thing that's more fun than writing new code is deleting old code. We can now delete a bunch of files from our full-framework project:

- PostDAO.cs
- IPostDAO.cs
- Post.cs
- PostType.cs
- PostComment.cs

You'll need to fix up your LbNet context class to just the following:

```c#
public partial class LbNet : DbContext
{
    public LbNet(): base("name=LbNet")
    {
    }
    
    public virtual DbSet<User> Users { get; set; }
}
```

It's great to delete these entities as you go, so that you can see the progress that you're making, and so that if you need to write more code in the meantime you won't accidentally reference the old full-framework Db context code.

## Moving UserDAO into dotnet standard project

Let's do the same thing here. Move the UserDAO.cs file into the standard project and hit compile, what happens?

It should fail in a few sections:

- Hasher
- Base32Encoder
- Totp
- VerificationWindow

Start by moving Hasher.cs into the standard project. It should fail on two references:

- KeyDerivationPrf
- KeyDerivation

If you search for "KeyDerivation" in nuget, or if you google "KeyDerivation dotnet standard" what do you find?

Confusing, the `Microsoft.AspNetCore.Cryptography.KeyDerivation` package targets **dotnet standard**! Even though it's in the Microsoft.AspNetCore namespace! Add the package, open up Hasher.cs and change the using statement to this:

```c#
using Microsoft.AspNetCore.Cryptography.KeyDerivation;
```

The Hasher class should now be ok. But what about `Base32Encoder` and `Totp`? Totp needs a nuget package named Otp.NET. Install that. The API has slightly changed in the dotnet standard version, you'll need to change it to this:

```c#
Base32Encoding.ToBytes(actualQrCode)
```

This brings up an important issue. If we were to install a separate library for Base 32 decoding we would have to pick one that targets dotnet standard, and check its dependencies for both dot net framework and dotnet core. If you search for the `SimpleBase` nuget package, the latest version is targeting dotnet standard 2.1 - which is compatible with dotnet 5, but not full framework! However if you pick version 2.1, you can see it supports dotnet standard 2.0. Always check this!

Congrats, you've ported the UserDAO class to dotnet standard, and identified a dependency (Hasher.cs), moved it, fixed it's dependencies.

However that was quite a tricky task. As you can see it's very easy to get lost in a sea of dependencies. 

A better approach would have been to move the Hasher class first. Fixed that one, got it to compile and run, and then moved the UserDAO class. You can see that identifying the lower dependencies is what it's all about. 

### Removing the old nuget packages 

If your application runs ok, we can now go ahead and delete the UserDAO, and fully delete the LbNet.cs context class! 

We can also remove the Entity Framework nuget package from the full-framework project!

- Microsoft.AspNet.Providers
- Microsoft.AspNet.Providers.Core
- EntityFramework

Awesome!

### Conflicting versions

At some stage you might see the following warning:

```
warning MSB3277: Found conflicts between different versions of "Microsoft.AspNetCore.Cryptography.KeyDerivation" that could not be resolved.
```

This is where the "NuGet Consolidate" can come in handy. Right click on the **Solution** and click "Manage NuGet Packages for Solution", and click on the "Consolidate". It should show you which versions you have installed on which projects. You need to pick one so that dotnet knows which version to run. Update the LachlanBarclayNet project to use the same version as the LachlanBarclayNetDb project, hit "install", recompile, and the problem has gone away.


