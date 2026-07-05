# Primitive Family

The primitive family wraps native PHP values when lifecycle, hooks, validation, static helper dispatch, events, or fluent transformations are useful. Native values remain available through terminal helpers such as `val()`, `data()`, `field()`, and `unwrap()`.

## Core Primitives

- `Val`: generic wrapper behavior, snapshots, conditional chains, dynamic helpers, hooks.
- `Str`: string normalization, matching, casing, formatting, and repeat helpers.
- `Arr`: key/value checks, traversal, merge behavior, mapping, filtering, and ordering.
- `Num`: arithmetic, native scalar predicates, conversion, formatting, angles, trigonometry.
- `Flag`: boolean parsing and native boolean predicates.
- `Date`: date/time formatting, timestamps, intervals, calendar helpers.
- `Func`: callable inspection and invocation helpers.
- `Ref`: references, resources, stream handles, ownership, cursor movement, chunks.
- `Obj`: dynamic fields, typed structures, nested access, object projection.

## Naming Rules

- `make()` is the generic factory.
- Named constructors express lifecycle intent, such as `Ref::resource()`, `Ref::open()`, and `Ref::bind()`.
- `Class::is()` should mean the primitive's real type predicate.
- Global helpers are constructor/factory shortcuts, not alternate names for operations.
- Avoid helper names that collide with PHP built-ins or framework concepts.
