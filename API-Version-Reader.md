The **IApiVersionReader** interface defines the behavior of how an API version is read in its raw, unparsed form from the current HTTP request.  There are three methods for reading an API version provided out-of-the-box or you can implement your own. The default, configured API version reader is an instance of the **QueryStringApiVersionReader** class.

**ASP.NET Web API**
```c#
public interface IApiVersionReader
{
    string Read( HttpRequestMessage request );
}
```

**ASP.NET Core**
```c#
public interface IApiVersionReader
{
    string Read( HttpRequest request );
}
```

## Query String API Version Reader
The **QueryStringApiVersionReader** reads the requested API version from the requested query string. The default query string parameter name is **api-version**.  The constructor for this class accepts the name of a query string parameter so that an alternate query string parameter can be used.

```c#
// svc?api-version=2.0
services.AddApiVersioning(
    options => options.ApiVersionReader = new QueryStringApiVersionReader() );
```
```c#
// svc?v=2.0
services.AddApiVersioning(
    options => options.ApiVersionReader = new QueryStringApiVersionReader( "v" ) );
```

## Header API Version Reader
The **HeaderApiVersionReader** reads the requested API version from a HTTP request header. There is no default or standard HTTP header. You must define which HTTP header name or names contain the API version information. This method of API versioning does not conform to the [Microsoft REST Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md#12-versioning).

```c#
services.AddApiVersioning(
    options => options.ApiVersionReader = new HeaderApiVersionReader( "api-version" ) );
```

## Media Type API Version Reader
The **MediaTypeApiVersionReader** reads the requested API version from a HTTP media type request header. The supported headers are **Content-Type** and **Accept**. If both headers are present, then **Content-Type** is preferred. If the **Accept** header specifies qualities, then the API version associated with the highest quality is selected. This behavior is independent of media type negotiation. The default media type parameter is "**v**", but you may specify an alternate name. This method of API versioning does not conform to the [Microsoft REST Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md#12-versioning); however, it is generally accepted as one of the few, fully REST-compliant methods of versioning.

```c#
// Content-Type: application/json;v=2.0
services.AddApiVersioning(
    options => options.ApiVersionReader = new MediaTypeApiVersionReader() );
```

```c#
// Content-Type: application/json;version=2.0
services.AddApiVersioning(
    options => options.ApiVersionReader = new MediaTypeApiVersionReader( "version" ) );
```

## Query String or Header API Version Reader (< 1.1.0-*)
The **QueryStringOrHeaderApiVersionReader** reads the requested API version from the requested query string or a HTTP header.  A value specified in the query string parameter takes precedence over a HTTP header. This implementation is useful for existing services that support API versioning, but are not compliant with the  [Microsoft REST Guidelines](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md#12-versioning). The default query string parameter name is **api-version**.  The constructor for this class accepts the name of a query string parameter so that an alternate query string parameter can be used. No HTTP headers are defined by default.

```c#
services.AddApiVersioning(
    options => options.ApiVersionReader =
        new QueryStringOrHeaderApiVersionReader()
        {
            Headers = { "x-ms-version" }
        } );
```

## API Version Reader Composition (>= 1.1.0-*)
Beginning in release 1.1.0 and later, multiple **IApiVersionReader** implementations are combined using composition instead of inheritance. For convenience, you can use the provided, static method **ApiVersionReader.Combine** to compose multiple API version reading styles.

```c#
services.AddApiVersioning(
    options => options.ApiVersionReader = ApiVersionReader.Combine(
        new QueryStringApiVersionReader(),
        new HeaderApiVersionReader()
        {
            HeaderNames = { "api-version" }
        } ) );
```