# 04 Behaviors Hooks And Events

DevElation behavior support lets objects respond to events, transition through states, and expose hook points without hard-coding every extension path.

## Core Ideas

- `Behavior` describes something an object can do or respond to.
- `Event` describes something that happened.
- `State` describes a current condition.
- `Action` describes an operation to perform.
- `Meta` stores metadata about the behavior context.
- `Behaves` is the trait that gives classes behavior registration and dispatch.

## A Small Behavioral Object

```php
use BlueFission\Behavioral\Behaves;
use BlueFission\Behavioral\Behaviors\Event;

class ImportJob
{
    use Behaves;

    public function run(): void
    {
        $this->trigger(Event::STARTED);
        // work
        $this->trigger(Event::SUCCESS);
    }
}

$job = new ImportJob();

$job->when(Event::SUCCESS, function () {
    echo 'Import complete';
});

$job->run();
```

## States And Actions

Use events for moment-in-time notifications. Use states when the object should remember its current condition. Use actions when behavior should be executable as a named operation.

```php
$object->when(Event::FAILURE, function () {
    // report or recover
});
```

Storage, connections, parsing, services, and system utilities use the same behavioral model, so instrumentation can stay consistent across modules.

## DevElation Hooks

Many components call `DevElation::apply()` and `DevElation::do()` around key boundaries. Use hooks for cross-cutting work such as instrumentation, normalization, or custom integration behavior.

Good hook use cases:

- observing parser registration and render steps;
- logging storage reads and writes;
- adding metrics around connections;
- extending behavior without modifying core classes.

Avoid hooks for business logic that should be explicit in the service or domain class.

## Practical Rule

Prefer direct method calls for local logic. Reach for behaviors and hooks when multiple parts of a system need to observe, extend, or coordinate around the same lifecycle.

## Example Model

Use [examples/game/gangs.php](https://github.com/BlueFissionTech/develation/blob/master/examples/game/gangs.php) as the behavior model. The NPC uses `Behaves` and state transitions so decision logic is organized around behaviors rather than loose procedural branches.
