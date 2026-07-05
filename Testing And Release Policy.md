# Testing And Release Policy

DevElation supports PHP 8.2+ and should keep CI green on supported PHP versions before release. Optional service tests remain opt-in so clean installs do not require external databases, caches, sockets, or network services.

## Standard Validation

- `composer validate --strict`
- `vendor/bin/phpunit --do-not-cache-result`
- `git diff --check`
- production placeholder scan for TODO, FIXME, XXX, and temporary implementation notes

When a monolithic local PHPUnit run cannot finish because of harness output limits, run the same suite in grouped chunks and report that honestly. CI remains the release gate for supported PHP versions.

## Release Flow

- Alpha tags capture pre-stable feature increments.
- Stable tags should follow merged PRs, green CI, clean Composer validation, and documented release notes.
- Breaking changes require explicit approval and migration notes.
- Issues should remain open until human review confirms acceptance, even when PRs and releases are published.

## Current Releases

- v1.3.38-alpha: Ref primitive alpha.
- v1.3.39: first stable release after production-readiness cleanup.
