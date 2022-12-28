Versioning is an important aspect of any mature web service. Microsoft has published REST API guidelines that require that all compliant services must support explicit versioning. This ensures that clients can rely on services to be stable over time, while still enabling service changes and new features. The goal of the ASP.NET API Versioning project is to adhere to the [Microsoft REST Guidelines for versioning](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md#12-versioning) using the ASP.NET technology stack out-of-the-box, but there are numerous extensions and customizations that allow you to version your APIs however you like. Detailed information about the recommended guidance can be found in the [Microsoft REST Guidelines](https://github.com/Microsoft/api-guidelines).

ASP.NET API Versioning supports the following variants of ASP.NET:

**[ASP.NET Web API](https://www.nuget.org/packages/Asp.Versioning.WebApi)**

Everything you need to add service API versioning to your Web API applications and controller classes.

**[ASP.NET Web API and OData](https://www.nuget.org/packages/Asp.Versioning.WebApi.OData)**

Expands upon the service API versioning for Web API and adds OData-specific features for your OData v4.0 applications and OData controllers, including support for versioned Entity Data Models (EDMs).

**[ASP.NET Core](https://www.nuget.org/packages/Asp.Versioning.Http)**

Everything you need to add service API versioning to your ASP.NET Core applications and _Minimal APIs_.

**[ASP.NET Core MVC (Core)](https://www.nuget.org/packages/Asp.Versioning.Mvc)**

Expands upon the service API versioning for ASP.NET Core and adds support for controller classes.

**[ASP.NET Core and OData](https://www.nuget.org/packages/Asp.Versioning.OData)**

Expands upon the service API versioning for ASP.NET Core and adds OData-specific features for your OData v4.0 applications and OData controllers, including support for versioned Entity Data Models (EDMs).