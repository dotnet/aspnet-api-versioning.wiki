Although different variations of ASP.NET have distinct application initialization methods, careful consideration was taken to make the API versioning configuration as similar as possible across all applications models.

### ASP.NET Web API
The configuration for ASP.NET Web API applications typically occurs in the **Register** method of the **WebApiConfig.cs** file. To enable API versioning support with the default options, use the following configuration:
```c#
public static void Register( HttpConfiguration configuration )
{
    configuration.AddApiVersioning();

    // remaining web api setup omitted for brevity
}
```

If you intend to use the [URL path versioning](Versioning-via-the-URL-Path) method, then you also need to register the appropriate route constraint:

```c#
public static void Register( HttpConfiguration configuration )
{
    var constraintResolver = new DefaultInlineConstraintResolver()
    {
        ConstraintMap =
        {
            ["apiVersion"] = typeof( ApiVersionRouteConstraint )
        }
    };
    configuration.MapHttpAttributeRoutes( constraintResolver );
    configuration.AddApiVersioning();

    // remaining setup omitted for brevity
}
```

Custom route constraints in ASP.NET Web API can only be configured through the **MapHttpAttributeRoutes** method. This method is only expected to be called once in an application. Since API versioning may be added to an existing application, you must explicitly add the route constraint to ensure the current configuration does not break.

This is also the same basic setup for OData v4.0 applications, except that you do not need to add any route constraints or map attribute routes. OData uses its own route constraints and convention-based routing. For more information, see the topic on [API versioning with OData](API-Versioning-with-OData).

### ASP.NET Core
The configuration for ASP.NET Core applications typically occur in the **ConfigureServices** method of the **Startup.cs** file. To enable API versioning support with the default options, use the following configuration:

```c#
public void ConfigureServices( IServiceCollection services )
{
    services.AddMvc();
    services.AddApiVersioning();

    // remaining setup omitted for brevity
}
```

> NOTE: The following is required beginning in the 1.1 release candidate:

```c#
public void Configure( IApplicationBuilder app, IHostingEnvironment env )
{
    app.UseMvc();
    app.UseApiVersioning();

    // remaining setup omitted for brevity
}
```

The mechanism in which route constraints are configured is different than in ASP.NET Web API. For this reason, you do not need to explicitly register any additional route constraints to use [URL path versioning](Versioning-via-the-URL-Path) because it will be done for you.