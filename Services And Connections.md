# Services And Connections

DevElation services, requests, responses, mappings, clients, connections, process helpers, and system utilities provide reusable boundaries beneath Opus, BlueCore, Reactor, and microservice applications.

## Services

- `Application` maps request arguments and service execution without owning product policy.
- `Request` merges GET and POST data for unsupported methods and keeps file uploads explicit.
- `Response`, `Mapping`, `Service`, and `Client` classes are package-owned extension points.
- `Services\Client` is a base HTTP-backed integration contract; subclasses configure provider details.

## Connections

Connections wrap transport concerns such as stdio, streams, sockets, cURL, and database links. Use `Ref` at handle boundaries when ownership or lifecycle is clearer, but keep native PHP stream functions where exact resource behavior is required.

## Direction

Downstream packages should extend these contracts rather than duplicating one-off request parsing, client transport, stream ownership, or process-pipe handling.
