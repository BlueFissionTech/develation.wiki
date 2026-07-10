# 09 CLI System And Utilities

System tools cover terminal output, command-line arguments, process control, machine inspection, command discovery, async helpers, IPC, and small utility classes.

## CLI Output

```php
use BlueFission\Cli\Console;

$console = new Console();
$console->writeln($console->color('Starting up', 'green'));
$console->writeln($console->table(['Key', 'Value'], [
    ['mode', 'cli'],
    ['status', 'ready'],
]));
```

Use CLI helpers when scripts need readable output, progress, tables, prompts, ANSI formatting, or cursor control.

## Arguments

CLI request mapping is tested alongside services. Use argument parsing when a script should share conventions with service-style request handling.

## Process Execution

```php
use BlueFission\System\Process;

$process = new Process('php -v');
$process->start();
$output = $process->output();
$process->stop();

echo $output;
```

Use process helpers when behavior hooks, output capture, or lifecycle control are useful. Keep commands portable when library code must run across operating systems.

## Command Locator

```php
use BlueFission\System\CommandLocator;

$ffmpeg = CommandLocator::find('ffmpeg');

if ($ffmpeg) {
    // enable optional media tooling
}
```

Use command discovery for optional integrations. Do not assume a binary exists in every environment.

## Utility Guards

```php
use BlueFission\Utils\Util;

$count = 0;
while (true) {
    Util::parachute($count, 1000);
    // work
}
```

Use guards to prevent runaway loops or unsafe long-running routines.

## Small Storage

```php
use BlueFission\Utils\Util;

Util::store('last_job', ['id' => 7, 'status' => 'done']);
$result = Util::store('last_job');
```

Use this for small CLI/session-like values, not as a replacement for application storage.

## Memory Pool

```php
use BlueFission\Utils\Mem;

$object = new stdClass();
Mem::register($object);
Mem::assess();
Mem::flush();
```

Use `Mem` when you need a lightweight object memory pool with optional cleanup behavior.

## Async And IPC

Async helpers cover promises, forks, sockets, and basic asynchronous helpers. IPC provides lightweight inter-process communication. Use them for small orchestration patterns and keep heavier distributed workflows in a dedicated queue or service layer.

## Example Models

Use [examples/cli/report.php](https://github.com/BlueFissionTech/develation/blob/master/examples/cli/report.php) for CLI args, console tables, progress, status output, and prompts.

Use [examples/game/gangs.php](https://github.com/BlueFissionTech/develation/blob/master/examples/game/gangs.php) for a more narrative CLI flow that combines terminal interaction with behavioral state changes.
