---
name: kill-ai-handroll
description: Audit code for hand-rolled implementations that duplicate standard library, platform APIs, or mature dependencies. Use when reviewing AI-generated changes, before adding a parser, formatter, icon map, focus manager, retry loop, or other infrastructure, when the user says "手搓", "重复造轮子", "reinventing the wheel", or "hand-rolled", or when making a build-vs-reuse decision. Produces an evidence-backed prioritized report; edits only after the user selects a finding.
---

# Kill AI Handroll

Find code that should not have been written from scratch. Report evidence, options, and risk. Do not confuse "short" with "hand-rolled", and do not confuse "a library exists" with "this library fits".

The default mode is **audit only**. A report or plan does not authorize broad rewrites.

## Mission

Answer one question for every suspicious implementation:

> Is this solving a problem that the standard library, the platform, an existing dependency, or a mature maintained package already solves better?

If the answer is yes, say what should replace it and what it will cost. If the answer is no, say why keeping it is justified.

## Non-goals

- Do not rewrite the repository during an audit.
- Do not add a dependency merely to make a file shorter.
- Do not flag every utility, helper, or small mapping.
- Do not recommend a package based only on a search result, download count, or stars.
- Do not treat similarity as proof of duplication.
- Do not hide uncertainty. Mark candidates as candidates.

## Modes

- **Audit** (default): inspect only; return a ranked report with evidence and recommendations.
- **Plan**: audit plus a migration sequence, tests, and rollback points; still do not edit.
- **Remediate**: only after the user selects a finding. Make one behavior-preserving change at a time.

If the user asks to "fix everything", push back once with the highest-value finding and ask for scope. A broad rewrite is not an audit.

## 1. Frame the scope

Establish before scanning:

- Scope: a diff, a directory, a package, or the whole repository.
- Languages and frameworks involved.
- Project rules: `AGENTS.md`, `CONTRIBUTING.md`, `REVIEW.md`, `docs/decisions/`, `docs/dependencies.md`.
- Existing checks: `just check`, lint, typecheck, tests, component/codegen guards.
- Whether dependency changes are in scope.

For a diff, start with `git diff --stat` and `git diff <base>...HEAD`. For a repository, start from manifests and entry points, not a blind recursive search.

## 2. Inventory what already exists

Before proposing anything:

1. Search the repository for an existing implementation or a near-duplicate helper.
2. Read `package.json`, `go.mod`, lockfiles, and manifests for dependencies already installed.
3. Check platform APIs: Node, Electron, browser, React, Go standard library.
4. Read relevant ADRs and project policy. A rejected option stays rejected unless there is new evidence.
5. Check whether the suspicious code is used at all.

A dependency already installed but unused is a stronger signal than a new library suggestion.

## 3. Scan for candidates

Use the agent's available search and read tools. This skill intentionally ships **no scanner script**: semantics matter more than regex coverage.

Read [references/scan-queries.md](references/scan-queries.md) for queries and language-specific starting points. Use them as candidate generators, never as proof.

High-signal categories:

- Hand-maintained extension/type tables: icons, languages, MIME types, file categories.
- Parsers for standard formats: Markdown, YAML, TOML, JSON5, CSV, URLs, query strings, globs.
- Formatters: dates, times, relative time, numbers, bytes, pluralization, locales.
- Syntax highlighting, tokenizers, diffing, code fences.
- UI behavior: focus traps, dialogs, popovers, click-outside, keyboard navigation, drag/drop, virtual lists, scroll locking.
- Security and correctness primitives: IDs, randomness, hashing, path traversal checks, input validation, permissions.
- Infrastructure: retry/backoff, debounce, state machines, event buses, queues.
- Coverage that will keep growing: new file types, new languages, new providers.

Read [references/taxonomy.md](references/taxonomy.md) for the full taxonomy and examples of justified hand-written code.

## 4. Verify each candidate

For each candidate, collect:

- File and line.
- Symbol/function and its call sites.
- Actual behavior, not just its name.
- Edge cases and failure modes already handled.
- Whether an existing dependency or platform API covers it.
- Whether the candidate is reachable, tested, and maintained.
- Migration surface: callers, public types, persistence, tests.

Do not report a candidate that has no call sites unless the recommendation is `delete`.

### External facts: use the primary source

When a finding depends on an external API, package, framework, platform behavior,
license, release, or security claim, verify it against a primary source. Do not
rely on memory, search snippets, blog posts, AI summaries, or another repository's
description.

Required source checks:

- **Official documentation** for the exact version used by the project.
- **Official source code, release notes, changelog, or tests** when behavior or
  edge cases are not clear from the documentation.
- **Release/tag/commit** for any package or repository claim.
- **Access date** and the version checked.

If the official docs and official source code disagree, report the released
version's behavior and cite both. If the primary source cannot be accessed,
mark the finding `unverified` and do not recommend a replacement.

Record the citation in the finding:

```text
Source: <official URL> (version/tag, accessed YYYY-MM-DD)
```

Popularity, download counts, stars, and third-party comparisons are supporting
signals only. They never replace the official source.

### Solution hierarchy: official first

When an official solution fits, use it. Do not keep a local implementation
merely because it already exists or because migration takes effort.

Prefer, in order:

1. **Language/runtime standard library** or platform API.
2. **First-party/official package** for the framework (for example, CodeMirror's
   own language packages, Electron APIs, React APIs).
3. **An approved dependency already in the project**, used through its supported API.
4. **A mature maintained third-party package** with a clear fit and evidence.
5. **Hand-written code** only when no higher option fits. This requires an ADR or
   a justified `keep` with evidence, not "it is only a small helper" and not
   "migration is inconvenient".

A wrapper is acceptable only when it enforces a real project boundary, policy,
or contract. Do not add a second mapping table, duplicate formatter, compatibility
shim, or parallel code path to avoid doing the official migration.

### Elegance standard

An elegant remediation:

- Has one canonical implementation, not a second map or parallel helper.
- Uses the framework's documented composition and extension points.
- Removes the old path after migrating callers; no permanent shim.
- Keeps public behavior stable unless the change is explicitly approved.
- Has behavior tests at the boundaries where the old implementation was fragile.
- Adds no speculative abstraction or "just in case" adapter.

If a solution is merely "less work" but leaves duplicate logic, it is not a valid
recommendation.

### Mature solution report

A finding must report **mature solution options**, not only an official citation.
For every option, include:

- Option name and type: standard library, platform API, existing dependency,
  internal module, or external package.
- Official source and version/tag/access date.
- Maintenance: latest official release, release cadence, repository activity.
- Adoption: downloads/stars are supporting signals; say whether adoption is strong,
  moderate, or unknown.
- License, security, compatibility, bundle/runtime cost.
- Fit: what behavior it covers, what it does not cover, migration cost.
- Why it is or is not the recommended option.

Also include a `keep` option when the current code may be justified. A report that
lists only one library without comparing the stdlib/platform/existing dependency
and the keep option is incomplete. The official/first-party option must appear
first in the comparison when one exists.

A `keep` recommendation is only valid when at least one is true:

- No official, standard, existing, or mature package covers the behavior.
- The local code is a deliberate, tested policy/business boundary.
- The migration cost genuinely exceeds the maintenance risk, with evidence.
- A dependency would violate a security, licensing, startup, or distribution constraint.

"Migration is more work" is not enough.

Official source answers **"is this claim true?"**  
Maturity and adoption answer **"is this a sane dependency?"**  
Fit and elegance answer **"is this the right design?"** All three are required.

### Library evaluation

For every proposed replacement, check:

- Official documentation for the version in use.
- Official source code, release notes, or tests where behavior matters.
- License compatibility.
- Latest official release and recent maintenance activity.
- Security advisories and dependency tree.
- Framework/runtime compatibility (for example React 19, Electron, Go version).
- Bundle/runtime cost.
- API stability and migration cost.
- Whether the project already depends on a narrower tool that is sufficient.

Downloads and stars are supporting evidence, not the decision. If a package is small and healthy but maintained by one person, say so and rate the risk.

## 5. Classify the finding

Use exactly one primary action:

- `replace`: an existing capability is a clear fit; remove the hand-written version.
- `wrap`: the library is a fit but needs a thin adapter or policy layer.
- `keep`: the code is project-specific, trivial, or the migration cost exceeds the benefit.
- `delete`: the code is dead duplication or unused infrastructure.
- `needs-adr`: the tradeoff is significant enough to require a documented decision first.

A finding may include a secondary action, but do not blur the recommendation.

## 6. Score the report

Read [references/scoring.md](references/scoring.md) for the full rubric.

For each finding report:

- Priority: `P0`, `P1`, `P2`.
- Confidence: `high`, `medium`, `low`.
- Effort: `small`, `medium`, `large`.
- Risk: behavior, compatibility, bundle, security, migration.
- Evidence quality: direct call sites and tests versus inference.

P0 is reserved for correctness, security, data loss, or inaccessible UI behavior. A style preference is not P0.

## 7. Write the report

Use [references/report-template.md](references/report-template.md). Keep the summary short and put evidence under each finding.

The report must contain:

1. Scope and what was not scanned.
2. Summary counts.
3. Ranked findings in `P0`, `P1`, `P2` order.
4. A `keep` / exception section with reasons.
5. For each finding, mature solution options and the recommended one.
6. For each finding, a concrete remediation plan with files, tests, rollout,
   rollback, and verification.
7. Proposed structural guards for repeated classes.
8. Verification steps for any proposed change.

Never present a regex hit as a confirmed defect. Use `candidate` language when the evidence is incomplete.

## 8. Remediation

Only start after the user selects findings.

Before editing, write the remediation plan for the selected finding:

- Exact files and symbols to change.
- Behavior that must remain identical.
- New or updated tests.
- Dependency and generated-type changes.
- Rollout and rollback steps.
- Verification commands.

Then execute:

- One finding per change set.
- Preserve user-visible behavior unless the user explicitly changes it.
- Add or update a test that would fail under the old behavior where appropriate.
- Update callers, contracts, docs, and generated types together.
- Do not remove an old path until every caller is migrated.
- Do not add a compatibility shim unless the project explicitly requires one.
- Remove the old path once every caller is migrated; do not leave parallel implementations.
- Re-run the narrow test suite for the affected subsystem, then the project gate.

If the migration reveals that the library is a poor fit, stop and return to the report. Do not force the replacement.

## 9. Harden the lesson

A repeated finding is not a documentation problem. It is a missing structural guard.

For every class of issue that appears more than once:

- Propose one concrete check: lint rule, AST rule, CI script, or test.
- Define the positive and negative cases.
- Identify the exact paths it should scan.
- State the false-positive boundary.
- Add the guard only after the current finding is fixed.

If the rule needs judgment and cannot be encoded, make the instruction prominent and add the real failure example. Do not pretend a prose rule is a hard gate.

## Evidence standard

A finding is only as good as its evidence.

Include:

- `path:line` and the symbol.
- A short description of the current behavior.
- The existing or proposed capability.
- Why the replacement is behaviorally equivalent.
- What tests or call sites prove the claim.
- The official source, version/tag, and access date for external claims.
- What was not verified.

Do not use "looks like", "probably", or "could be replaced" without labeling it as a candidate and explaining the missing evidence.

## False positives

Keep these unless there is a concrete replacement:

- Business rules and policy decisions.
- Small glue code with no meaningful edge cases.
- Project-specific wire/protocol mappings that are part of the product contract.
- A deliberately narrow wrapper that gives the rest of the codebase a stable interface.
- Code that must remain dependency-free for startup, security, or distribution reasons.

A justified exception is a valid result. A report with no findings is better than a padded report.

## Hard rules

- Audit before editing.
- Evidence before recommendation.
- Primary source before external claim.
- Mature options before a single recommendation.
- Existing dependency before new dependency.
- Standard library and platform API before a package.
- One change at a time.
- No mass codemods from an audit.
- No silent dependency additions.
- No claiming a check exists when only prose was added.

## References

- [Taxonomy](references/taxonomy.md): what counts as hand-rolling, and what does not.
- [Scan queries](references/scan-queries.md): search starting points by language and category.
- [Scoring](references/scoring.md): priority, confidence, build-vs-reuse, and false-positive rules.
- [Report template](references/report-template.md): the expected output shape.
