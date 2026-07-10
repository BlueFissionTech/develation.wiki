# 05 Data Storage And Queues

The data layer provides consistent read/write patterns across files, sessions, databases, queues, logs, schema validation, and graph utilities. Most data classes are behavior-aware, so success, failure, and processed events can be observed.

## Core Building Blocks

- `Data` standardizes read, write, save, and delete actions.
- `Storage` adds activation, contents, assignment, and persistence.
- `Datasource` adapts external data sources.
- `Queues` provide in-memory and persistent FIFO/FILO work queues.
- `Log` writes structured messages to file, email, or system logs.
- `Schema` validates and transforms structured input.
- `Graph` models lightweight nodes and edges.

## Disk Storage

```php
use BlueFission\Data\Storage\Disk;

$store = new Disk([
    'location' => __DIR__ . '/data',
    'name' => 'cache.json',
]);

$store->activate()->read();
$payload = (array)($store->contents() ?? []);
$payload['last_run'] = time();

$store->assign($payload);
$store->write();
```

Use disk storage for small application files, caches, local state, and simple persisted payloads.

## Session Storage

```php
use BlueFission\Data\Storage\Session;

$session = new Session(['name' => 'todos']);
$session->activate()->read();

$todos = (array)($session->contents() ?? []);
$todos[] = ['task' => 'Ship docs'];

$session->assign($todos);
$session->write();
```

Use session storage for user-scoped values that should survive across requests.

## Schema Validation

```php
use BlueFission\Data\Schema;

$schema = new Schema([
    'name' => ['type' => 'string', 'required' => true],
    'age' => ['type' => 'int', 'default' => 0],
    'active' => ['type' => 'bool', 'default' => true],
    'tags' => ['type' => 'array', 'items' => ['type' => 'string']],
], ['strict' => true]);

$result = $schema->transform([
    'name' => 123,
    'age' => '42',
    'tags' => ['alpha', 9],
]);

if ($schema->errors()) {
    // handle validation errors
}
```

Use schema validation at boundaries: request input, imported data, queue payloads, and persisted configuration.

## Queues

```php
use BlueFission\Data\Queues\Queue;

Queue::setMode(Queue::FIFO);
Queue::enqueue('jobs', ['id' => 1, 'task' => 'sync']);
$job = Queue::dequeue('jobs');
```

Use queues for small internal work buffers. For durable distributed jobs, pair this pattern with a real backing store and explicit retry policy.

## Logs

```php
use BlueFission\Data\Log;

$log = new Log(['file' => 'application.log']);
$log->push('queue processed')->write();
```

Use logs as part of lifecycle handling, especially around storage, connections, and services.

## Graphs

```php
use BlueFission\Data\Graph\Graph;

$graph = new Graph([], false);
$graph->connect('a', 'b', ['weight' => 2]);
$graph->connect('b', 'c', ['weight' => 1]);

$path = $graph->shortestPath('a', 'c', function (array $edge): int {
    return (int)($edge['weight'] ?? 1);
});
```

Use graph utilities when a simple in-memory relationship model is enough and a full graph database would be excessive.

## Example Models

Use [examples/todo](https://github.com/BlueFissionTech/develation/tree/master/examples/todo) as the storage model. It shows the session storage pipeline: `activate()`, `read()`, mutate through `Arr`, `assign()`, and `write()`.

Use [examples/comments](https://github.com/BlueFissionTech/develation/tree/master/examples/comments) as a second model for session-backed structured data, voting, and re-rendering through Vibe templates.
