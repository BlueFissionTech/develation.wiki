# 02 Primitives And Helpers

The primitive family is the heart of DevElation. Each wrapper gives PHP values a consistent, fluent surface while preserving access to the original value through `val()`.

## Choose A Primitive

- `Val` is the base wrapper for general values.
- `Str` is for strings and string transformations.
- `Arr` is for array checks, mapping, filtering, and collection-like operations.
- `Num` is for numeric checks and arithmetic.
- `Flag` is for booleans and conditional value flows.
- `Obj` is for dynamic objects, fields, constraints, serialization, and events.
- `Date` is for timestamps, formatted dates, timezone-aware values, and comparisons.
- `Func` is for callable values and function-like composition.
- `Collection`, `Group`, and `Hierarchical` organize repeatable or nested value sets.

## Static Checks

Primitive classes expose native-style checks so code reads consistently across value types:

```php
use BlueFission\Str;

if (Str::is('DevElation')) {
    // string-compatible value
}
```

The production release direction is to keep names short and obvious. Numeric predicates should read like `Num::isInt()` rather than verbose names such as `isIntStrict()`.

## Fluent Values

```php
$name = str('  blue fission  ')
    ->trim()
    ->val();
```

```php
$total = num('42')
    ->plus(num(8))
    ->val();
```

```php
$items = arr(['first', 'second'])
    ->push('third')
    ->val();
```

Use `val()` to return to plain PHP values at boundaries such as templates, JSON responses, database writes, or external libraries.

## Conditional Value Flow

`iVal`-style conditional operations support a useful split between bitwise work and conditional copy work.

When there is no open `if` block, calls such as `and`, `or`, and `xor` operate directly on the root value as native bitwise operations:

```php
$value = num(0b1100)
    ->and(0b1010)
    ->val();
```

When `if` opens a conditional block, the subsequent operations run against a working copy. That copy becomes temporary state until a branch commits it with `then()` or `otherwise()`, or the block is explicitly closed with `endif()`.

```php
$value = num(10)
    ->if(fn ($n) => $n > 5)
        ->plus(num(2))
    ->then()
    ->val();
```

Use `endif()` when you need to abandon or close the temporary context and return to the true value without committing a branch.

## Dynamic Fields, Slots, And Constraints

Configurable objects separate dynamic data members from dynamic behavior:

- `field()` registers or reads dynamic members.
- `slot()` registers dynamic methods.
- `constraint()` attaches validation rules to fields.

Fields are the data shape of an object. Once a field is registered, it can be accessed through the field API or directly as a property:

```php
$product = obj()
    ->field('name', 'Notebook')
    ->field('price', 12.99);

$product->field('sku', 'NB-001');

echo $product->name; // Notebook
echo $product->sku;  // NB-001
```

For example, this prints `foobar`:

```php
$obj = obj();
$obj->field('test', 'foobar');

echo $obj->test;
```

Slots are different: use them for callable behavior that should feel like a method on that value family class.

```php
use BlueFission\Obj;

Obj::slot('label', function () {
    return $this->name . ' (' . $this->sku . ')';
});

echo $product->label();
```

Constraints validate dynamic fields:

```php
$product->constraint('price', fn ($value) => $value >= 0);
```

Fields are good for configurable object data. Slots are good for small, local behavior. Prefer explicit classes when behavior becomes shared domain logic.

## Object Values

`Obj` is a dynamic value object. Use it when you need fields, transformations, events, JSON representation, and constraints without defining a full entity class immediately.

```php
$product = obj()
    ->field('sku', 'NB-001')
    ->field('name', 'Notebook')
    ->field('active', true);

echo json_encode($product);
```

## Dates

`Date` wraps common timestamp and formatting work:

```php
$date = datetime('2026-07-05');

echo $date->format('Y-m-d');
echo $date->timestamp();
```

## Collections

Use `Collection` for ordered sets, `Group` for grouped values, and `Hierarchical` when relationships matter. These are useful before you reach for heavier persistence or ORM-style structures.

## Design Rule

Use primitives where they clarify intent or compose better than a native call. Do not wrap every PHP operation automatically. The cleanest DevElation code still knows when plain PHP is the right shape.

## Example Models

Use [examples/helpers/workflow.php](https://github.com/BlueFissionTech/develation/blob/master/examples/helpers/workflow.php) as the primitive-family model. It demonstrates helper entrypoints and fluent value work in a single non-interactive script.

Use [examples/todo](https://github.com/BlueFissionTech/develation/tree/master/examples/todo) as the model for primitives inside a small web flow: todos are shaped with `Arr`, due dates use `Date`, and template data is prepared before rendering.
