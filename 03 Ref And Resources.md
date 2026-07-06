# 03 Ref And Resources

`BlueFission\Ref` is the primitive for reference-like values and runtime handles. It follows the `Val` family style while keeping raw PHP interop available through `val()` and `unwrap()`.

## When To Use Ref

Use `Ref` when a reference, stream, pipe, or object handle benefits from:

- explicit caller-owned versus Ref-owned close policy;
- hookable read and write boundaries;
- lifecycle events for read, write, connect, and close;
- cursor helpers such as seek, tell, rewind, EOF checks, truncation, and chunked reads;
- fluent metadata for mode, target, status, or subsystem ownership.

Keep native PHP resource handling when wrapping would hide a low-level API contract or when a call site only touches a handle once.

## Predicate

`Ref::is($value)` is the primitive type predicate. It should be used like an `is_resource`-style check, but with DevElation semantics:

```php
use BlueFission\Ref;

if (Ref::is($handle)) {
    // native resource, readable/writable/closeable object handle,
    // callable object handle, or a value explicitly bound through Ref::bind()
}
```

It should not treat scalar paths, URLs, or arbitrary non-null values as references.

## Constructors By Intent

Use the constructor that says what is happening:

```php
$ref = Ref::make($value);      // wrap an arbitrary value
$ref = ref($value);            // helper form of make
$ref = Ref::bind($variable);   // bind a PHP variable by reference
```

For already-open handles:

```php
$handle = fopen('php://temp', 'r+');

$ref = Ref::resource($handle, ['owned' => false]);
```

`Ref::resource()` does not open anything. It wraps an existing resource or handle. It defaults to caller-owned behavior, so `close()` should not close the handle unless ownership is explicitly set.

For lifecycle-managed streams:

```php
$ref = Ref::open('php://temp', ['mode' => 'r+']);
```

`Ref::open()` calls `fopen()` and wraps the result as owned. Prefer it when Ref should manage the stream lifecycle. Prefer `fopen()` plus `Ref::resource()` when another API owns the handle.

## Read And Write

```php
$ref = Ref::open('php://temp', ['mode' => 'r+']);

$ref->write('payload');
$ref->rewind();

$payload = $ref->read();
$ref->close();
```

## Cursor Helpers

`Ref` is thorough enough for real stream workflows without trying to become a full filesystem abstraction.

```php
$ref = Ref::open('php://temp', ['mode' => 'r+']);

$ref->write('alpha beta gamma');
$ref->seek(6);
$position = $ref->tell();
$ref->rewind();
```

Use cursor helpers when the stream position is part of your logic. Use native calls if the surrounding API already expects direct stream operations.

## Chunked Reads

Chunking is useful when a file or stream could be too large to load at once:

```php
$ref = Ref::open($target);

foreach ($ref->chunks(8192) as $chunk) {
    // process the chunk
}

$ref->close();
```

## Truncation

Truncation belongs on `Ref` because it is a stream lifecycle operation:

```php
$ref->rewind()->truncate();
```

Use it carefully. Production code should make ownership and intent obvious before truncating a resource.

## Migration Pattern

Migrate native resource call sites only when `Ref` improves ownership, behavior consistency, or readability. Good candidates include stream classes, process pipes, file handles, memory streams, queue handles, hash normalization, and parser utilities that read from streams.

Avoid creating Ref features that are not used by the library itself. A primitive should earn its surface through real use.
