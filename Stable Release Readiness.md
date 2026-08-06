# Stable Release Readiness

DevElation is ready for the first stable release candidate once the current issue batch is reviewed and merged.

## Final Issue Batch

- `Application::run()` converts associative request maps to positional message arguments before fallback dispatch so PHP 8.2 named-argument semantics do not break CLI routing.
- Vibe macros render each `@invoke` from a fresh argument scope, preventing stale rendered content from leaking between repeated invocations.
- `FileSystem::mkdir()` supports explicit recursive creation and permissions while rejecting targets outside the configured root.
- `FileSystem::copy()` and `move()` are concrete package-owned operations with status and event metadata.
- `Authenticator` accepts injected login-attempt storage so lockout state does not have to reuse the credential datasource.
- Source placeholder cleanup removed lingering TODO/FIXME-style production comments and stale debug fragments.

## Validation

- `composer validate --strict` passed.
- `composer audit` passed with no security advisories.
- Focused PHPUnit coverage passed for application dispatch, parser macro invocation, FileSystem, and Authenticator behavior.
- Split PHPUnit coverage passed across primitives, services, data, parsing, HTML, examples, collections, behavior, connections, CLI, network, security, system, utils, prototypes, and async tests. Optional integration tests that require external services remain opt-in.
- `git diff --check` passed, with only line-ending normalization warnings.

## Stable Release Gate

Before tagging the stable release, confirm CI is green on the release branch, review the public README/wiki/Pages wording, and verify the Packagist package resolves to the canonical GitHub repository.