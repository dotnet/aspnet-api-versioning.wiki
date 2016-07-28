All services should be explicitly versioned. In rare cases, however, you may have a service that is version-neutral. A common scenario is a health check service that behaves the exact same way, regardless of API version. This might also apply to a legacy service that doesn't support API versioning. To opt individual services out of API versioning, a service must indicate that it is version-neutral:

### ASP.NET Core
```c#
[ApiVersionNeutral]
[RoutePrefix( "api/[controller]" )]
public class HealthController : Controller
{
    [HttpGet( "ping" )]
    public IActionResult Ping() => Ok();
}
```

A version-neutral controller using the query string method will not require that a client specify an API version. A version-neutral controller using the URL path method will match any well-formed API version in the URL path segment.

### ASP.NET Core
```c#
[ApiVersionNeutral]
[Route( "api/v{version:apiVersion}/[controller]" )]
public class HealthController : Controller
{
    [HttpGet( "ping" )]
    public IActionResult Ping() => Ok();
}
```

It is not possible to have some versions of a controller that are API version-neutral and other versions of the same controller require an explicit API version.  If the route of an API version-neutral service matches any other service, it will result in an ambiguous match (e.g. server error).