The **IApiVersionReader** interface defines the behavior of how an API version is read in its raw, unparsed form from the current HTTP request.  There are three methods for reading an API version provided out-of-the-box or you can implement your own. The default, configured API version reader is an instance of the **QueryStringApiVersionReader** class.

**ASP.NET Web API**
```c#
public interface IApiVersionSelector
{
    ApiVersion SelectVersion( HttpRequestMessage request, ApiVersionModel model );
}
```

**ASP.NET Core**
```c#
public interface IApiVersionSelector
{
    ApiVersion SelectVersion( HttpRequest request, ApiVersionModel model );
}
```

## Query String API Version Reader
The **QueryStringApiVersionReader** reads the requested API version from the requested query string. The default query string parameter name is **api-version**.  The constructor for this class accepts the name of a query string parameter so that an alternate query string parameter can be used.

```c#
services.AddApiVersioning(
    o => o.ApiVersionReader =
        new QueryStringApiVersionReader( "version" ) );
```

## Header API Version Reader
The **HeaderApiVersionReader** reads the requested API version from a HTTP request header. There is no default or standard HTTP header. You must define which HTTP header name or names contain the API version information. This method of API versioning does not conform to the [Microsoft REST Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md#12-versioning).

```c#
services.AddApiVersioning(
    o => o.ApiVersionReader =
        new HeaderApiVersionReader( "api-version" ) );
```

## Query String or Header API Version Reader
The **QueryStringOrHeaderApiVersionReader** reads the requested API version from the requested query string or a HTTP header.  A value specified in the query string parameter takes precedence over a HTTP header. This implementation is useful for existing services that support API versioning, but are not compliant with the  [Microsoft REST Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md#12-versioning). The default query string parameter name is **api-version**.  The constructor for this class accepts the name of a query string parameter so that an alternate query string parameter can be used. No HTTP headers are defined by default.

```c#
services.AddApiVersioning(
    o => o.ApiVersionReader =
        new QueryStringOrHeaderApiVersionReader()
        {
            Headers = { "x-ms-version" }
        } );
```