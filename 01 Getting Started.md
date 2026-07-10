# 01 Getting Started

DevElation is organized around graceful PHP objects: small primitives with clear value semantics, fluent methods, and optional hooks. The library is broad, but the entrypoint is simple: install it, load Composer autoloading, and choose the smallest primitive that describes the work.

## Install

```bash
composer require bluefission/develation
```

Then load Composer in your application or script:

```php
require __DIR__ . '/vendor/autoload.php';
```

## First Script

```php
$title = str('  DevElation tutorial  ')
    ->trim()
    ->val();

echo $title;
```

Global helpers such as `val()`, `str()`, `arr()`, `num()`, `flag()`, `func()`, `ref()`, `obj()`, `collect()`, `datetime()`, `filesystem()`, `doc()`, and `directory()` create DevElation objects. The helper creates the object; the object owns the behavior.

## The Mental Model

DevElation uses a few recurring ideas:

- A primitive wraps a PHP value and exposes a fluent interface.
- `val()` returns or updates the current value.
- Static methods mirror native PHP predicates and helpers where it improves readability.
- Behavior-aware classes can emit events and pass through hooks.
- Storage, services, parsing, and system utilities reuse those same conventions.

## A Small End-To-End Example

```php
use BlueFission\DataTypes;

$names = arr(['Ada Lovelace', 'Grace Hopper'])
    ->map(fn (string $name): string => str($name)->trim()->val())
    ->reverse()
    ->join(', ')
    ->val();

$record = obj(['count' => 3], ['count' => DataTypes::NUMBER]);
$record->exposeValueObject();
$total = $record->field('count')->plus(num(2))->val();

$document = doc()->contents('Processed: ' . $names);
$timestamp = datetime('2026-07-04')->timestamp();
```

The important part is the boundary: use DevElation while transforming data, then call `val()` when plain PHP values are needed.

## Reference Or Tutorial?

Use the README when you need the full feature list. Use this wiki when you are learning the library or deciding which area fits a task.

## Example Model

After this lesson, run or read [examples/helpers/workflow.php](https://github.com/BlueFissionTech/develation/blob/master/examples/helpers/workflow.php). It is the broadest model for the helper surface because it touches `arr()`, `collect()`, `str()`, `num()`, `flag()`, `datetime()`, `filesystem()`, `doc()`, HTTP helpers, and hashing without needing a web server.

## Next Step

Continue with [[Primitives And Helpers|02 Primitives And Helpers]]. Most of the rest of the library becomes easier once the value family feels natural.
