# 08 Parsing HTML And Templates

DevElation includes a lightweight parsing system used by Vibe templates. It also provides server-side HTML helpers for forms, tables, templates, and XML.

## Parser Quick Start

```php
use BlueFission\Parsing\Parser;
use BlueFission\Parsing\Registry\TagRegistry;
use BlueFission\Parsing\Registry\RendererRegistry;
use BlueFission\Parsing\Registry\ExecutorRegistry;
use BlueFission\Parsing\Registry\PreparerRegistry;

TagRegistry::registerDefaults();
RendererRegistry::registerDefaults();
ExecutorRegistry::registerDefaults();
PreparerRegistry::registerDefaults();

$template = <<<'VIBE'
{#let name="World"}
Hello {$name}
VIBE;

$parser = new Parser($template);
echo $parser->render();
```

Register defaults once during bootstrap so custom tags and renderers are available across the process.

## File Templates

```php
use BlueFission\HTML\Template;

$template = new Template([
    'file' => 'page.vibe',
    'template_directory' => __DIR__ . '/templates',
    'module_directory' => __DIR__ . '/templates',
]);

$template->assign(['name' => 'World']);
echo $template->render();
```

`Template` can load from configured relative paths or explicit absolute paths. Keep template paths controlled and avoid treating templates as arbitrary file access.

## Default Vibe Tags

The default parser supports:

- block tags: `#let`, `#if`, `#each`, `#while`, `#await`;
- inline tags: `=` and `$`;
- template tags: `@template`, `@section`, `@output`;
- includes: `@include`, `@import`;
- tools: `@macro`, `@invoke`;
- loop helpers: `{@current}`, `{@index}`, and `{.field}`.

## Layouts And Sections

```vibe
@template('layout.vibe')
@section('main')
Hello {$name}
@endsection
```

```vibe
Header:@output('main'):Footer
```

Use layouts when several views share a frame. Use includes for reusable fragments.

## Scoped Loops

Inside `#each`, the active item is available as `current`.

```vibe
{#each items=chapters glue="|"}
{$current.title}
@include('sections.vibe')
{/each}
```

A nested partial can use the current item:

```vibe
{#each items=current.sections glue=","}{.title}{/each}
```

This supports both same-file nested loops and include-based composition.

## Attribute Interpolation

Quoted attributes support `[[...]]` placeholders and first-pass filters:

```vibe
{=bookBlueprint
    -> generatedBook
    thread="book:[[book.slug|slug]]:chapter:[[chapter|pad:2]]"
    label="Chapter [[chapter|pad:2]] / [[section.title|default:Untitled]]"
}
```

Supported filters include `trim`, `lower`, `upper`, `slug`, `slugify`, `pad`, and `default`.

## HTML Forms

```php
use BlueFission\HTML\Form;

$form = Form::open('/submit', 'signup');
$form .= Form::field('text', 'email', 'Email');
$form .= Form::field('password', 'password', 'Password');
$form .= Form::field('submit', 'save', '', 'Create Account');
$form .= Form::close();

echo $form;
```

## HTML Tables

```php
use BlueFission\HTML\Table;

$table = new Table([
    'headers' => ['Name', 'Value'],
]);

$table->content([
    ['Framework', 'DevElation'],
    ['License', 'MIT'],
]);

echo $table->render();
```

## Extending The Parser

To add a tag, define it in `TagRegistry`, implement an element class, register a renderer, and optionally add executor or preparer behavior. Use hooks when you need instrumentation or controlled extension without patching core parser classes.

## Example Models

Use [examples/todo/templates](https://github.com/BlueFissionTech/develation/tree/master/examples/todo/templates) to study a small form-oriented Vibe layout.

Use [examples/comments/templates](https://github.com/BlueFissionTech/develation/tree/master/examples/comments/templates) to study a repeatable threaded view with counts, votes, and composed template data.
