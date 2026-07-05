# Philosophy And Roadmap

DevElation is the low-level PHP substrate for Blue Fission projects. It owns primitive wrappers, resources, storage abstractions, behaviors, services, connections, parsing, CLI, and helper conventions.

## Stable Baseline

- v1.3.37-alpha captured the pre-Ref master state.
- v1.3.38-alpha introduced Ref, resource lifecycle helpers, Val conditional chain behavior, and scalar predicate cleanup.
- v1.3.39 is the first stable release after production-readiness cleanup.

## Adjacent Suite Alignment

- Materia and Kyber should consume documented helper surfaces rather than duplicate primitives.
- Opus, BlueCore, and add-ons should own application assembly while using DevElation for reusable values, services, data, dispatch, and resource contracts.
- Automata, JenSS, and Annex should compose DevElation for values, hooks, storage, parsing, and lifecycle boundaries without moving automation policy into this package.
- Reactor integration should focus on predictable values, forms, templates, request/response contracts, and bindings.

## Near Term

1. Keep stable CI green across supported PHP versions.
2. Expand examples around Ref, storage substitution, service mapping, and primitive idioms.
3. Add a concise GitHub Pages site using the DevElation circle logo and Blue Fission branding.
4. Audit downstream suites for helper duplication that belongs in DevElation.
5. Open package-specific issues for breaking migrations instead of forcing them into DevElation.
