# Scoring and decisions

## Priority

| Priority | Meaning |
| --- | --- |
| `P0` | Correctness, security, data loss, unrecoverable behavior, or a blocking accessibility issue |
| `P1` | Repeated maintenance cost, coverage that will keep growing, a broken migration path, or a clear duplicate of an existing dependency |
| `P2` | Local cleanup, dead code, unnecessary abstraction, or a low-risk readability improvement |

Priority is impact, not effort. A one-line security bug is still P0.

## Confidence

| Confidence | Meaning |
| --- | --- |
| `high` | Read the implementation, callers, tests, and a primary source for the replacement |
| `medium` | Implementation and callers read; replacement fit is likely but one assumption remains |
| `low` | Pattern matched or architecture inferred; not enough evidence to change code |

Low-confidence items belong in a separate candidate list or in "not verified". Do not mix them with confirmed findings.

## Effort and risk

Estimate separately:

- **Effort**: small (one file), medium (one subsystem), large (cross-cutting or migration).
- **Risk**: behavior, compatibility, security, bundle size, migration, data.
- **Migration surface**: number of callers, public types, persisted data, generated code.

A replacement that removes 200 lines but requires a risky data migration is not automatically a win.

## Build-vs-reuse decision

Choose `replace` only when all of these are true:

- The official/standard/first-party capability (or a genuinely mature package when none exists) covers the required behavior.
- The library or platform is maintained and license-compatible.
- Integration does not change public behavior.
- Migration and verification are understood.
- The project does not already have a narrower, sufficient tool.

Choose `wrap` when:

- The capability fits, but its API or policy is too broad.
- The project needs a stable adapter for contracts or security.
- A thin adapter is simpler than forking or duplicating.

Choose `keep` when:

- No official/standard/existing/mature option covers the behavior.
- The logic is a deliberate business or policy boundary.
- It is trivial glue with no meaningful edge cases and no growing coverage.
- A dependency would add unacceptable startup, security, or distribution cost.
- Migration cost genuinely exceeds maintenance risk, with evidence.

Do not choose `keep` only because migration is inconvenient. Do not leave a
second map, duplicate helper, or compatibility shim merely to avoid the official
migration.

Choose `delete` when:

- There are no callers.
- It is a stale duplicate.
- The implementation was only a placeholder and is now unused.

Choose `needs-adr` when:

- The replacement changes a public contract or persistence format.
- The library choice is contentious.
- The migration is large enough that future maintainers need the reasoning.

## Library evaluation

Use evidence, not popularity alone.

- Source: official documentation and official source code/tests for the version in use.
- License: compatible with the project's distribution.
- Maintenance: recent official release or active repository; explain if not.
- Adoption: downloads/stars are supporting signals, not proof. Report the signal and its limits.
- Official-first: show the stdlib/platform/first-party option first; explain if it does not fit.
- Elegance: prefer one canonical implementation and delete the superseded path.
- Alternatives: compare the stdlib/platform/existing dependency, at least one mature package, and keep.
- Security: advisories, dependency tree, recent fixes.
- Compatibility: framework/runtime/platform versions.
- Size: initial bundle and runtime memory where relevant.
- API: stable, documented, testable.
- Replacement cost: callers, tests, generated types, docs.

If the library is smaller and better scoped than the alternative, say so. If the only choice is a large framework for one helper, `keep` may be correct.

## False-positive rules

Do not report:

- A three-line business conversion.
- A deliberate adapter around a dependency.
- A wire type or generated type wrapper.
- A feature-specific status map that is not a standard format.
- A local fallback that is tested and only used when the preferred capability is unavailable.
- Code that must remain dependency-free for startup or security reasons.

When the boundary is unclear, report a `candidate` with the exact missing evidence. Do not turn uncertainty into a confident recommendation.

## Guard threshold

A single finding can be fixed directly. A repeated class needs a structural guard.

Propose a guard when:

- The same hand-rolled category appears in two or more changes.
- A reviewer has corrected the same mistake twice.
- A new dependency is routinely bypassed.
- A generated or standard artifact is routinely edited by hand.

The guard proposal must include:

- The exact pattern or path.
- Positive and negative examples.
- The check location (lint, AST rule, CI script, test).
- The false-positive boundary.
- The migration needed before enabling it.

Text-only policy is the fallback when judgment cannot be encoded. It is not a substitute for a check that can be written.
