Services are versioned using a major and minor version scheme with an optional version group and status.  The version format has the following forms:

_\[Version Group.\]\<Major\>.\<Minor\>\[-Status\]_

_\<Version Group\>\[\<Major\>\[.Minor\]\]\[-Status\]_

A version group has the format of *YYYY-MM-DD*.  This component can be used in your services to logically group service endpoints.  The version status allows you to provide a condition to a version such as **Alpha**, **Beta**, **RC**, and so on.  While the status is optional, either the version group or the major and minor versions must be specified.

## Requesting a Version of a Service
By default, clients must explicitly request the version of a service via the **api-version** query string parameter or URL path segment per the [Microsoft REST Guidelines for versioning](https://github.com/Microsoft/api-guidelines/blob/master/Guidelines.md#12-versioning). It is possible to customize this behavior for legacy and other non-compliant services, which will be covered in the **Advanced Versioning** topic.

## Versioning Examples
The following outlines examples of various service version formats:
* /api/foo?api-version=1.0
* /api/foo?api-version=2.0-Alpha
* /api/foo?api-version=2015-05-01.3.0
* /api/v1/foo
* /api/v2.0-Alpha/foo
* /api/v2015-05-01.3.0/foo