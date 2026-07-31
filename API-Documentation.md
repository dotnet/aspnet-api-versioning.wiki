Adding documentation is often the final, pivotal step in making your versioned services available to clients and fosters their utilization. While there are many approaches to documenting your services, OpenAPI (formerly Swagger) has quickly become the de facto method for describing REST services.

The ASP.NET API versioning project provides several new API explorer implementations that make it easy to add versioning into your OpenAPI configurations. Each of these API explorers do all of the heavy lifting to discover and collate your REST services by API version. They do not directly rely on nor use any external OpenAPI libraries so that you can use them for other scenarios as well.

Any OpenAPI generator such as [Microsoft][openapi-ms], [Swashbuckle][openapi-swashbuckle-old], or [NSwag][openapi-nswag] that leverage the API Explorer can be used.

## ASP.NET Core [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.Mvc.ApiExplorer.svg)](https://www.nuget.org/packages/Asp.Versioning.Mvc.ApiExplorer) [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.OpenApi.svg)](https://www.nuget.org/packages/Asp.Versioning.OpenApi)

>Applies to ASP.NET Core 10.0+. For earlier versions, see the [previous examples](../tree/release/8.1/examples/AspNetCore/WebApi) with [Swashbuckle][openapi-swashbuckle].

Everything you need to add versioned documentation to your Minimal and controller-based APIs using the [API Explorer extensions](https://www.nuget.org/packages/Asp.Versioning.Mvc.ApiExplorer), [OpenAPI extensions](https://www.nuget.org/packages/Asp.Versioning.OpenApi), and [Scalar].

```c#
var builder = WebApplication.CreateBuilder( args );

// only required if you're using controllers
builder.Services.AddControllers();

builder.Services.AddProblemDetails();
builder.Services.AddApiVersioning()
                .AddMvc() // ← bring in MVC (Core); not required for Minimal APIs
                .AddApiExplorer(
                     // (optional) format the version as "'v'major[.minor][-status]"
                     options => options.GroupNameFormat = "'v'VVV" )
                .AddOpenApi(
                     // (optional) apply Scalar-specific transformers
                     options => options.Document.AddScalarTransformers()
                );

var app = builder.Build();

// configure OpenAPI and Scalar to use a document per version
app.MapOpenApi().WithDocumentPerVersion();
app.MapScalarApiReference(
    options =>
    {
        var descriptions = app.DescribeApiVersions();

        for ( var i = 0; i < descriptions.Count; i++ )
        {
            var description = descriptions[i];
            var isDefault = i == descriptions.Count - 1;

            options.AddDocument( description.GroupName, description.GroupName, isDefault: isDefault );
        }
    } );

// only required if you're using controllers
app.MapControllers();

app.Run();
```

Review the following example projects for additional setup and configuration options:

- [OpenAPI Example](../tree/main/examples/AspNetCore/WebApi/OpenApiExample)
- [Minimal OpenAPI Example](../tree/main/examples/AspNetCore/WebApi/MinimalOpenApiExample)

## ASP.NET Core with gRPC [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.Grpc.svg)](https://www.nuget.org/packages/Asp.Versioning.Grpc) [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.Grpc.ApiExplorer.svg)](https://www.nuget.org/packages/Asp.Versioning.Grpc.ApiExplorer) [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.OpenApi.svg)](https://www.nuget.org/packages/Asp.Versioning.OpenApi)

Everything you need to add versioned documentation to your gRPC APIs using the [API Explorer extensions](https://www.nuget.org/packages/Asp.Versioning.Grpc.ApiExplorer), [OpenAPI extensions](https://www.nuget.org/packages/Asp.Versioning.OpenApi), and [Scalar].

```c#
var builder = WebApplication.CreateBuilder( args );

builder.Services.AddApiVersioning()
                .AddGrpc()
                .AddApiExplorer(
                     // (optional) format the version as "'v'major[.minor][-status]"
                     options => options.GroupNameFormat = "'v'VVV" )
                .AddGrpcApiExplorer()
                .AddOpenApi(
                     // (optional) apply Scalar-specific transformers
                     options => options.Document.AddScalarTransformers()
                );

var app = builder.Build();
var greeter = app.NewVersionedApi( "Greeter" );

greeter.MapGrpcService<GreeterService>()
       .HasApiVersion( 1.0 )
       .HasApiVersion( 2.0 )
       .HasApiVersion( 3.0 );

// configure OpenAPI and Scalar to use a document per version
app.MapOpenApi().WithDocumentPerVersion();
app.MapScalarApiReference(
    options =>
    {
        var descriptions = app.DescribeApiVersions();

        for ( var i = 0; i < descriptions.Count; i++ )
        {
            var description = descriptions[i];
            var isDefault = i == descriptions.Count - 1;

            options.AddDocument( description.GroupName, description.GroupName, isDefault: isDefault );
        }
    } );

app.Run();
```

Review the following example projects for additional setup and configuration options:

- [gRPC OpenAPI Example](../tree/main/examples/AspNetCore/WebApi/GrpcOpenApiExample)

## ASP.NET Core with OData [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.OData.ApiExplorer.svg)](https://www.nuget.org/packages/Asp.Versioning.OData.ApiExplorer) [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.OpenApi.svg)](https://www.nuget.org/packages/Asp.Versioning.OpenApi)

Everything you need to add versioned documentation to your OData controllers using the [API Explorer extensions](https://www.nuget.org/packages/Asp.Versioning.OData.ApiExplorer), [OpenAPI extensions](https://www.nuget.org/packages/Asp.Versioning.OpenApi), and [Scalar].

```c#
var builder = WebApplication.CreateBuilder( args );

builder.Services.AddControllers().AddOData();
builder.Services.AddProblemDetails();
builder.Services.AddApiVersioning()
                .AddOData( options => options.AddRouteComponents() )
                .AddODataApiExplorer(
                     // (optional) format the version as "'v'major[.minor][-status]"
                     options => options.GroupNameFormat = "'v'VVV" )
                .AddOpenApi(
                     // (optional) apply Scalar-specific transformers
                     options => options.Document.AddScalarTransformers()
                );

var app = builder.Build();

// configure OpenAPI and Scalar to use a document per version
app.MapOpenApi().WithDocumentPerVersion();
app.MapScalarApiReference(
    options =>
    {
        var descriptions = app.DescribeApiVersions();

        for ( var i = 0; i < descriptions.Count; i++ )
        {
            var description = descriptions[i];
            var isDefault = i == descriptions.Count - 1;

            options.AddDocument( description.GroupName, description.GroupName, isDefault: isDefault );
        }
    } );

app.MapControllers();
app.Run();
```

Review the following example projects for additional setup and configuration options:

- [OData OpenAPI Example](../tree/main/examples/AspNetCore/OData/ODataOpenApiExample)
- [Partial OData OpenAPI Example](../tree/main/examples/AspNetCore/OData/SomeODataOpenApiExample)

[openapi-ms]: https://learn.microsoft.com/en-us/aspnet/core/fundamentals/openapi/overview
[openapi-swashbuckle-old]: https://github.com/domaindrivendev/Swashbuckle.WebApi
[openapi-swashbuckle]: https://github.com/domaindrivendev/Swashbuckle.AspNetCore
[openapi-nswag]: https://github.com/RicoSuter/NSwag
[Scalar]: https://scalar.com/

## ASP.NET Web API (Classic) [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.WebApi.svg)](https://www.nuget.org/packages/Asp.Versioning.WebApi)

Everything you need to add versioned documentation to your API controllers using [API Explorer extensions](https://www.nuget.org/packages/Asp.Versioning.WebApi.ApiExplorer) with [Swashbuckle][openapi-swashbuckle-old].

```c#
config.AddApiVersioning();

// (optional) format the version as "'v'major[.minor][-status]"
var apiExplorer = config.AddVersionedApiExplorer( o => o.GroupNameFormat = "'v'VVV" );

config.EnableSwagger(
    "{apiVersion}/swagger",
    swagger =>
    {
        swagger.MultipleApiVersions(
            ( apiDescription, version ) => apiDescription.GetGroupName() == version,
            info =>
            {
                foreach ( var group in apiExplorer.ApiDescriptions )
                {
                    info.Version( group.Name, $"Example API {group.ApiVersion}" );
                }
            } );
    } )
 .EnableSwaggerUi( swagger => swagger.EnableDiscoveryUrlSelector() );
```

Review the [example](../tree/main/examples/AspNet/WebApi/OpenApiWebApiExample) project for additional setup and configuration options.

## ASP.NET Web API with OData (Classic) [![NuGet Package](https://img.shields.io/nuget/v/Asp.Versioning.WebApi.OData.svg)](https://www.nuget.org/packages/Asp.Versioning.WebApi.OData)

Everything you need to add versioned documentation to your OData controllers using the [OData API Explorer extensions](https://www.nuget.org/packages/Asp.Versioning.OData.ApiExplorer) with [Swashbuckle][openapi-swashbuckle-old].

```c#
configuration.AddApiVersioning();

var modelBuilder = new VersionedODataModelBuilder( configuration )
{
    ModelConfigurations = { new MyModelConfiguration() }
};

configuration.MapVersionedODataRoutes( "odata", "api", modelBuilder );

// (optional) format the version as "'v'major[.minor][-status]"
var apiExplorer = configuration.AddODataApiExplorer( o => o.GroupNameFormat = "'v'VVV" );

configuration.EnableSwagger(
    "{apiVersion}/swagger",
    swagger =>
    {
        swagger.MultipleApiVersions(
            ( apiDescription, version ) => apiDescription.GetGroupName() == version,
            info =>
            {
                foreach ( var group in apiExplorer.ApiDescriptions )
                {
                    info.Version( group.Name, $"Example API {group.ApiVersion}" );
                }
            } );
    } )
 .EnableSwaggerUi( swagger => swagger.EnableDiscoveryUrlSelector() );
```

Review the following example projects for additional setup and configuration options:

- [OData OpenAPI Example](../tree/main/examples/AspNet/OData/OpenApiODataWebApiExample)
- [Partial OData OpenAPI Example](../tree/main/examples/AspNet/OData/SomeOpenApiODataWebApiExample)

**Note:** This API explorer does not directly tie into [Swashbuckle with OData](https://github.com/rbeauchamp/Swashbuckle.OData) because that project also prescribes how API versioning is performed, which is incompatible with this project.