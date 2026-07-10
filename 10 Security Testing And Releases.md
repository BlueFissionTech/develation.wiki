# 10 Security Testing And Releases

Production readiness for DevElation depends on safe helper naming, clear ownership semantics, optional integrations that do not break clean installs, and repeatable test commands.

## Hashing

```php
use BlueFission\Security\Hash;

$hash = new Hash('sha256');
$digest = $hash->hash('payload');

if ($hash->verify('payload', $digest)) {
    echo 'valid';
}
```

## HMAC

```php
$signature = $hash->hmac('payload', getenv('APP_SIGNING_SECRET'));
```

Keep secrets in environment variables or a secret manager. Do not hard-code them in source, tests, docs, or examples.

## File Checksums And Content IDs

```php
$checksum = $hash->checksumFile('/path/to/file.txt');
$contentId = $hash->contentId(['id' => 7]);
```

Use checksums for file integrity and content IDs for deterministic object identity.

## Supported Algorithms

```php
$algorithms = Hash::algorithms();
$ok = Hash::supports('sha256');
```

Check algorithm support before depending on optional hashing behavior.

## Test Commands

```bash
composer install
vendor/bin/phpunit --do-not-cache-result
vendor/bin/phpunit --do-not-cache-result tests/Parsing
vendor/bin/phpunit --do-not-cache-result tests/Cli
```

Optional integrations are skipped unless enabled. This keeps the default test suite useful on clean machines.

## Optional Integration Variables

- Network tests: `DEV_ELATION_NETWORK_TESTS=1` or `RUN_NETWORK_TESTS=1`.
- MySQL tests: `DEV_ELATION_MYSQL_HOST`, `DEV_ELATION_MYSQL_PORT`, `DEV_ELATION_MYSQL_USER`, `DEV_ELATION_MYSQL_PASS`, `DEV_ELATION_MYSQL_DB`.
- MongoDB tests: `DEV_ELATION_MONGO_URI`.
- Memcached tests: `DEV_ELATION_MEMCACHED_HOST`, `DEV_ELATION_MEMCACHED_PORT`.
- DB queue tests: `DEV_ELATION_DBQUEUE_TESTS=1` plus MySQL settings.
- Email tests: `DEV_ELATION_EMAIL_TESTS=1`.

## Release Audit Checklist

Before a stable release:

1. Run the default PHPUnit suite.
2. Run focused suites for changed areas.
3. Search for lingering TODO markers and convert viable work into issues.
4. Review native PHP calls in touched areas, especially resource operations, JSON helpers, cursor operations, filesystem handles, and encoding/decoding boundaries.
5. Keep native calls when they are clearer than wrappers.
6. Use DevElation primitives when they clarify ownership, behavior, or consistency.
7. Confirm docs and examples avoid secrets, local-only paths, and unsupported promises.
8. Confirm optional services remain opt-in.

## Refactor Rule

Do not add library surface simply because it might be useful. Add it when the library uses it, tests cover it, and the method makes the primitive family more coherent.

## Example Models

Use [examples/http/api_packet.php](https://github.com/BlueFissionTech/develation/blob/master/examples/http/api_packet.php) for deterministic content IDs, request traces, and JSON packet output.

Use [tests/Examples/ExamplesSmokeTest.php](https://github.com/BlueFissionTech/develation/blob/master/tests/Examples/ExamplesSmokeTest.php) as the model for keeping non-interactive examples executable as the helper surface evolves.
