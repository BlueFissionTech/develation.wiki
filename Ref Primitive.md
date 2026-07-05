# Ref Primitive

`Ref` is the DevElation primitive for references, native resources, stream handles, process pipes, and lifecycle-oriented object handles. It keeps raw PHP interop available while adding ownership policy, metadata, hooks, read/write helpers, cursor helpers, truncation, and chunked reads.

## Constructor Intent

- `Ref::make(value)` and `ref(value)` wrap arbitrary values on the `Val` family surface.
- `Ref::resource(handle, options)` wraps an already-open handle and defaults to caller-owned. It does not open anything.
- `Ref::open(target, options)` performs `fopen()` and wraps the resulting stream as owned.
- `Ref::bind(value)` binds to a PHP variable by reference.

## Predicate

`Ref::is(value)` returns true for native resources, readable/writable/closeable object handles, callable object handles, or values explicitly bound through `Ref::bind()`. It does not treat scalar paths or arbitrary non-null values as references.

## Stream Helpers

Use `read()`, `line()`, `write()`, `tell()`, `seek()`, `rewind()`, `eof()`, `truncate()`, and `chunks()`. `chunks(length)` is generator-based so consumers can process large streams incrementally.

## Boundary Rule

Use `Ref` where ownership, lifecycle, hooks, or readability improve the code. Keep native resource checks and stream functions where exact PHP behavior is required.
