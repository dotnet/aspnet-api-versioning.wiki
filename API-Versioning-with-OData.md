Service API versioning using OData v4.0 is similar to the normal configuration with a few slight variations. Each implemented OData controller has an associated entity set and each entity set is defined in an Entity Data Model (EDM). Once we introduce API versioning, each versioned OData controller now needs an EDM per API version. To satisfy this requirement, we'll use the new **[VersionedODataModelBuilder](Versioned-ODataModelBuilder)**, build a collection of EDMs for each API version, and then map a set of routes for them.

## ASP.NET Web API and OData v4.0 with OWIN
```c#
public class Startup
{
    public void Configuration( IAppBuilder appBuilder )
    {
        var configuration = new HttpConfiguration();
        var httpServer = new HttpServer( configuration );

        configuration.AddApiVersioning();

        var modelBuilder = new VersionedODataModelBuilder( configuration )
        {
            ModelConfigurations =
            {
                new PersonModelConfiguration()
            }
        };

        configuration.MapVersionedODataRoute( "odata", "api", modelBuilder );
        appBuilder.UseWebApi( httpServer );
    }
}
 ```

 ## ASP.NET Core and OData v4.0
```c#
public class Startup
{
    public void ConfigureServices( IServiceCollection services )
    {
        services.AddControllers();
        services.AddApiVersioning();
        services.AddOData().EnableApiVersioning();
    }

    public void Configure( IApplicationBuilder app )
    {
        app.UseRouting();
        app.UseEndpoints(
            endpoints =>
            {
                var modelBuilder = new VersionedODataModelBuilder()
                {
                    ModelConfigurations =
                    {
                        new PersonModelConfiguration()
                    }
                };
                endpoints.MapControllers();
                endpoints.MapVersionedODataRoute( "odata", "api", modelBuilder );
            });
    }
}
 ```

OData defines route prefixes when the routes are mapped. To use a route prefix, you need to either explicitly build up an EDM for a specific API version. In earlier versions of API versioning, the route constraint name **must** be `apiVersion`. Beginning in 3.0, you can customize the route constraint name in the [ApiVersioningOptions](API-Versioning-Options
).

 ## ASP.NET Web API and OData v4.0
```c#
public class Startup
{
    public void Configuration( IAppBuilder appBuilder )
    {
        var configuration = new HttpConfiguration();
        var httpServer = new HttpServer( configuration );

        configuration.AddApiVersioning();

        var modelBuilder = new ODataConventionModelBuilder();
        var modelConfigurations = new[] { new PersonModelConfiguration() };
        var apiVersion = new ApiVersion( 1, 0 );

        foreach ( var modelConfiguration in modelConfigurations )
        {
            modelConfiguration.Apply( modelBuilder, apiVersion );
        }

        var models = new[] { modelBuilder.GetEdmModel() };

        configuration.MapVersionedODataRoute( "odata-bypath", "v{apiVersion}", models );
        appBuilder.UseWebApi( httpServer );
    }
}
```

## ASP.NET Core and OData v4.0
 ```c#
public class Startup
{
    public void ConfigureServices( IServiceCollection services )
    {
        services.AddControllers();
        services.AddApiVersioning();
        services.AddOData().EnableApiVersioning();
    }

    public void Configure( IApplicationBuilder app )
    {
        app.UseRouting();
        app.UseEndpoints(
            endpoints =>
            {
                var modelBuilder = new ODataConventionModelBuilder();
                var modelConfigurations = new[] { new PersonModelConfiguration() };
                var apiVersion = new ApiVersion( 1, 0 );

                foreach ( var modelConfiguration in modelConfigurations )
                {
                    modelConfiguration.Apply( modelBuilder, apiVersion );
                }

                var models = new[] { modelBuilder.GetEdmModel() };

                endpoints.MapControllers();
                endpoints.MapVersionedODataRoute( "odata", "v{version:apiVersion}", models );
            });
    }
}
 ```

or build the EDMs for all API versions.

## ASP.NET Web API and OData v4.0
```c#
public class Startup
{
    public void Configuration( IAppBuilder appBuilder )
    {
        var configuration = new HttpConfiguration();
        var httpServer = new HttpServer( configuration );

        configuration.AddApiVersioning();

        var modelBuilder = new VersionedODataModelBuilder( configuration )
        {
            ModelConfigurations =
            {
                new PersonModelConfiguration()
            }
        };

        configuration.MapVersionedODataRoute( "odata-bypath", "v{apiVersion}", modelBuilder );
        appBuilder.UseWebApi( httpServer );
    }
}
```

## ASP.NET Core and OData v4.0
 ```c#
public class Startup
{
    public void ConfigureServices( IServiceCollection services )
    {
        services.AddControllers();
        services.AddApiVersioning();
        services.AddOData().EnableApiVersioning();
    }

    public void Configure( IApplicationBuilder app )
    {
        app.UseRouting();
        app.UseEndpoints(
            endpoints =>
            {
                var modelBuilder = new VersionedODataModelBuilder()
                {
                    ModelConfigurations =
                    {
                        new PersonModelConfiguration()
                    }
                };

                endpoints.MapControllers();
                endpoints.MapVersionedODataRoute( "odata", "v{version:apiVersion}", modelBuilder );
            });
    }
}
 ```

The remainder of the OData configuration and setup remains unchanged.