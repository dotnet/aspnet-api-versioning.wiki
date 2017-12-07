API versioning provides [error responses](Error-Responses) that are compliant with the [standard error response format](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md#710-response-formats) by default. It is recommended that you do not change the error response conventions; however, there are a handful of scenarios were you might want to change the default error response. These include:

* Change the HTTP status code for a particular use case. For example, you might want to return HTTP status code 404 or 405 instead of 400 when an API version is not matched.
* Change the response payload.

Depending on the desired behavior, you can extend the **DefaultErrorResponseProvider** or you can implement your own **IErrorResponseProvider** from stratch.

To wire up an alternate error response behavior, replace the default provider with your own:

```c#
options => options.ErrorResponses = new MyErrorResponseProvider();
```