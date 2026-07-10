# 06 Connections And Networking

Connections manage lifecycle-oriented access to external systems. Network services provide lightweight HTTP, email, request, response, and IP helpers.

## Connection Types

- `Connection` is the abstract base with `open()`, `query()`, and `close()`.
- `Curl` handles HTTP requests through cURL.
- `Socket` handles low-level socket communication.
- `Stream` handles stream-based reads and writes.

Use these when lifecycle matters. If you only need a one-off helper, use the lighter `Net` classes.

## Curl

```php
use BlueFission\Connections\Curl;
use BlueFission\Behavioral\Behaviors\Event;

$curl = new Curl([
    'target' => 'https://api.example.com/users',
    'method' => 'GET',
]);

$curl->when(Event::SUCCESS, function () {
    echo 'Request completed.';
});

$curl->open();
$response = $curl->query(null)->result();
$curl->close();
```

Use `Curl` for REST APIs and partner integrations. Keep credentials in configuration or environment variables, not in source code or wiki examples.

## Stream

```php
use BlueFission\Connections\Stream;

$stream = new Stream([
    'target' => 'https://example.com/feed.csv',
    'context' => stream_context_create([
        'http' => [
            'method' => 'GET',
            'header' => 'Authorization: Bearer YOUR_API_TOKEN',
        ],
    ]),
]);

$stream->open();
$csv = $stream->query(null)->result();
$stream->close();
```

Use `Stream` when the transport itself is stream-oriented or when PHP stream contexts are the right level of control.

## Socket

```php
use BlueFission\Connections\Socket;

$socket = new Socket([
    'host' => 'printer.local',
    'port' => 9100,
]);

$socket->open();
$socket->query('Order #1234' . PHP_EOL . 'Ready for packing' . PHP_EOL);
$socket->close();
```

Use `Socket` for devices, internal services, or low-level protocols.

## HTTP Helpers

```php
use BlueFission\Net\HTTP;

$query = HTTP::query(['q' => 'search', 'page' => 2]);
$url = 'https://example.com/?' . $query;

if (HTTP::urlExists($url)) {
    echo 'URL is reachable';
}
```

## Email

```php
use BlueFission\Net\Email;

Email::sendMail(
    'ops@example.com',
    'no-reply@example.com',
    'Job finished',
    'The nightly sync completed successfully.'
);
```

## Request And Response Objects

Use `Net\Request`, `Net\Response`, `HTTPClient`, and `HTTPClientFactory` when you need PSR-style request/response composition. Use `Connections` when open/query/close lifecycle and behavior hooks matter more.

## Example Model

Use [examples/http/api_packet.php](https://github.com/BlueFissionTech/develation/blob/master/examples/http/api_packet.php) as the HTTP model. It builds a deterministic request/response packet without calling an external service, so it is safe for clean package checkouts while still showing URL, header, JSON, status, trace, and hash helpers.
