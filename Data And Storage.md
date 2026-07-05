# Data And Storage

DevElation data classes provide substitutable storage and data lifecycles for files, directories, memory, sessions, cookies, SQL, SQLite, Mongo, queues, schemas, and graphs.

## Contract

- Constructors should avoid surprising external side effects unless documented.
- `activate()`, `read()`, `write()`, `delete()`, `status()`, `data()`, `contents()`, and `query()` should remain predictable across storage implementations.
- Existence and reachability checks should be safe for missing targets.
- Optional database, cache, and network tests remain opt-in.

## Direction

Materia, Kyber, Opus, BlueCore, and microservices should use DevElation storage interfaces for common read/write/status behavior, while keeping domain-specific table names, schemas, and workflows in their own packages.

## Release Notes

The stable cleanup removed stale production TODO comments and confirmed login-attempt storage uses injected storage rather than a concrete datasource assumption.
