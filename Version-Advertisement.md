Splitting implemented service API versions across hosted applications or endpoints is a fairly common scenario.  There are several reasons why you might choose to split hosted endpoints, such as different run-time versions or traffic load balancing.

When service API versions are split across deployments, two issues arise:
1. The correct service API version cannot be selected across deployments.
2. The set of implemented service API versions cannot be aggregated across deployments.

## Service Gateway
The first issue can be remedied by a using a service gateway.  The gateway becomes responsible for obfuscating which endpoints host which API versions. The exact method in which gateways implement this functionality is at the discretion of service authors.

## Service API Version Advertisement
