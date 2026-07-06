# 07 Services And Application Flows

The `Services` namespace is a lightweight application shell for route mapping, service dispatch, and behavior-driven workflows. It is not a full MVC framework. It gives small applications and scripts a consistent way to accept input, map requests, and delegate work.

## Key Classes

- `Application` is the entry point for routing, behavior dispatch, and service registration.
- `Service` is the base service wrapper for behavior-based handlers.
- `Mapping` defines method, path, and callable.
- `Gateway` can preprocess requests before service execution.
- `Uri` parses and matches URI data.
- `Request` and `Response` hold service input and output.

## Map And Run

```php
use BlueFission\Services\Application;

$app = new Application(['name' => 'Demo']);

$app->map('get', '/health', function () {
    return 'ok';
});

$app->args()->process()->run();
```

This pattern works well for small HTTP-style or CLI-routed flows where the application should parse arguments, process mappings, and run the matched callable.

## Delegate A Service

```php
use BlueFission\Services\Application;
use BlueFission\Services\Service;

class UserService extends Service
{
    public function list()
    {
        return json_encode(['users' => []]);
    }
}

$app = new Application(['name' => 'Api']);
$app->delegate('users', UserService::class);
$app->map('get', '/users', [UserService::class, 'list']);

$app->args()->process()->run();
```

Use `Service` classes when a route needs state, dependencies, behavior hooks, or testable methods.

## Request Flow

A typical service flow is:

1. Create an `Application`.
2. Register one or more services.
3. Map method/path pairs to callables.
4. Let `args()` or request handling populate input.
5. Process and run.
6. Return a string, array, response object, or rendered output.

## When To Use It

Use `Services` for compact APIs, command-style flows, internal tools, package examples, or testable adapters. Use a larger framework when you need middleware stacks, routing packages, dependency injection containers, auth systems, and full HTTP lifecycle management.
