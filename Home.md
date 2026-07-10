<p align="center"><img src="https://raw.githubusercontent.com/BlueFissionTech/develation/master/docs/assets/develation-circle-logo.png" alt="DevElation logo" width="144"></p>

# DevElation Tutorial

DevElation is the Blue Fission base library for graceful PHP development. It wraps common PHP work, such as values, references, storage, behavior, parsing, services, network helpers, HTML, CLI tooling, and tests, behind small composable primitives.

The README is the full reference. This wiki is the tutorial path: start at lesson 1, then branch into the area you are actively using.

Install from [Packagist](https://packagist.org/packages/bluefission/develation) with `composer require bluefission/develation`. The canonical source repository is [BlueFissionTech/develation](https://github.com/BlueFissionTech/develation).

## Learning Path

1. [[Getting Started|01 Getting Started]] - install the package, understand the design, and write the first script.
2. [[Primitives And Helpers|02 Primitives And Helpers]] - use `Val`, `Str`, `Arr`, `Num`, `Flag`, `Obj`, `Date`, `Func`, and helper entrypoints.
3. [[Ref And Resources|03 Ref And Resources]] - wrap references, streams, resources, ownership, cursor movement, and chunks.
4. [[Behaviors Hooks And Events|04 Behaviors Hooks And Events]] - compose event-driven objects with states, actions, and hooks.
5. [[Data Storage And Queues|05 Data Storage And Queues]] - read, write, validate, queue, log, and model lightweight graph data.
6. [[Connections And Networking|06 Connections And Networking]] - use connection lifecycles, HTTP helpers, PSR-style requests, email, and IP utilities.
7. [[Services And Application Flows|07 Services And Application Flows]] - map routes, delegate services, and build small behavior-aware flows.
8. [[Parsing HTML And Templates|08 Parsing HTML And Templates]] - render Vibe templates, includes, loops, scoped data, forms, tables, and XML helpers.
9. [[CLI System And Utilities|09 CLI System And Utilities]] - use terminal output, argument parsing, process helpers, command lookup, async, IPC, and utility guards.
10. [[Security Testing And Releases|10 Security Testing And Releases]] - hash safely, run the test matrix, keep integrations opt-in, and prepare releases.

## Example Models

The repository examples are intentionally small and should be read as tutorial models:

- [Todo List](https://github.com/BlueFissionTech/develation/tree/master/examples/todo) - use this when learning session-backed storage, `Arr`, `Date`, Vibe templates, and controller-style form handling.
- [Comment Thread](https://github.com/BlueFissionTech/develation/tree/master/examples/comments) - use this when learning session storage, voting, `Str::pluralize()`, and template composition.
- [Helper Workflow](https://github.com/BlueFissionTech/develation/blob/master/examples/helpers/workflow.php) - use this when learning global helper entrypoints and primitive chaining.
- [CLI Status Report](https://github.com/BlueFissionTech/develation/blob/master/examples/cli/report.php) - use this when learning args, console tables, progress, and prompts.
- [CLI Territory Game](https://github.com/BlueFissionTech/develation/blob/master/examples/game/gangs.php) - use this when learning `Behaves`, behavioral state transitions, and CLI narration.
- [HTTP/API Packet](https://github.com/BlueFissionTech/develation/blob/master/examples/http/api_packet.php) - use this when learning request-shaped `Obj` data, HTTP helpers, headers, JSON, trace values, and hashes.

Read [examples/README.md](https://github.com/BlueFissionTech/develation/blob/master/examples/README.md) as the companion catalog for the lessons below.

## When To Use DevElation

Use DevElation when you want expressive PHP primitives with hooks and behavior-aware lifecycles. It is especially useful when a project benefits from consistent value handling, fluent transformations, event hooks, or small framework pieces without adopting a heavy application framework.

Keep native PHP calls when they are clearer, when a one-line native call is already obvious, or when wrapping would hide a low-level contract. DevElation should make intent more legible, not less.

## Source Material

This tutorial is sourced from the repository documentation: `README.md`, `datatypes.md`, `ref.md`, `behavior.md`, `data_management.md`, `connections.md`, `network_services.md`, `app_framework.md`, `parsing.md`, `html_tools.md`, `system_tools.md`, `utilities.md`, `security.md`, and `tests.md`.
