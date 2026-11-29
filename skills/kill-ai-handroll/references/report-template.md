# Report template

Use this shape for an audit. Adapt headings only when the project has a stronger convention.

## Summary

- **Scope:** what was scanned
- **Not scanned:** paths, languages, or checks intentionally skipped
- **Candidate findings:** N
- **Confirmed findings:** N
- **Replace / wrap / keep / delete / needs-adr:** N / N / N / N / N
- **Highest priority:** P0/P1/P2 or none

## Findings

Repeat one block per finding, ordered by priority then confidence.

### P1 — <short title>

- **Evidence:** `path/to/file.ts:42`, `symbolName`
- **Current behavior:** what the code does and why it is hand-rolled
- **Callers/tests:** where it is used; what proves it matters
- **Existing capability:** package, platform API, standard library, or internal helper
- **Migration surface:** files, public types, contracts, persisted data
- **Mature solution options:**

| Option | Type | Official source (version/date) | Maturity/adoption | Fit | Cost/risk |
| --- | --- | --- | --- | --- | --- |
| Official/standard option | stdlib / platform / first-party | ... | releases, adoption, maintenance | covers / misses | ... |
| Existing dependency | existing dep | ... | ... | ... | ... |
| Mature third-party | package | ... | ... | ... | ... |
| Keep current | local | n/a | n/a | exact current behavior | maintenance burden |

- **Recommendation:** `replace` | `wrap` | `keep` | `delete` | `needs-adr`
- **Official-first check:** what official/standard option exists; if not chosen, why
- **Elegance check:** what duplicate/shim/parallel path is removed
- **Why this option:** the decisive tradeoff
- **Effort:** small | medium | large
- **Risk:** behavior / compatibility / security / bundle / migration
- **Confidence:** high | medium | low
- **Remediation plan:**
  1. Change:
  2. Tests:
  3. Rollout:
  4. Rollback:
  5. Verification:
- **Notes:** unknowns and constraints

## Justified exceptions

List code that was investigated and should stay.

- `path/to/file.ts` — business-specific rule; no general library matches.
- `path/to/file.ts` — deliberate adapter for a public contract.

A short reason is enough. Do not pad the list.

## Not verified

Candidates that could not be confirmed:

- `path:line` — pattern hit; call sites not found.
- `path:line` — possible duplicate; behavior differs.

## Structural guards

For each repeated class:

### Guard: <name>

- **Finding class:**
- **Proposed check:** lint / AST / CI script / test
- **Paths:**
- **Must fail:**
- **Must not fail:**
- **False-positive boundary:**
- **Preconditions:** findings that must be fixed first

If a structural guard is not possible, explain why judgment is required and add the concrete failure example. Do not claim a guard exists when only prose was added.

## Suggested next actions

1. <highest-value finding>
2. <second finding>
3. <guard or cleanup>

Do not start with a mass migration. Start with the smallest change that removes the most risk.

## Sample finding

### P1 — Hand-maintained CodeMirror language map

- **Evidence:** `features/files/file-language.ts:7`, `languageFor`
- **Current behavior:** maps extensions to a small set of CodeMirror language extensions.
- **Callers/tests:** `FileEditor.tsx`; no direct tests for unknown extensions.
- **Existing capability:** `@codemirror/language-data` exposes `LanguageDescription.matchFilename`.
- **Mature solution options:**

| Option | Type | Official source (version/date) | Maturity/adoption | Fit | Cost/risk |
| --- | --- | --- | --- | --- | --- |
| CodeMirror language-data + `matchFilename` | first-party package | CodeMirror docs/source, 6.5.2, 2026-11-29 | official package, active | covers common languages; not `mdx`/`pyi` | small explicit overrides |
| Extend current map | local | n/a | n/a | exact current behavior | keeps maintenance burden |
| Keep current | local | n/a | n/a | no migration | coverage stays limited |

- **Recommendation:** `wrap`
- **Official-first check:** CodeMirror's own language-data is the official option and is preferred.
- **Elegance check:** remove the broad local map; keep only documented MDX/PYI overrides.
- **Why this option:** remove the broad map without losing current extensions.
- **Migration surface:** one editor component; no persisted data.
- **Effort:** medium
- **Risk:** unknown extensions must stay plain text; extra language packages.
- **Confidence:** high
- **Remediation plan:**
  1. Change: `FileEditor` to resolve `LanguageDescription`, load asynchronously, add MDX/PYI overrides.
  2. Tests: known, unknown, uppercase, MDX, PYI, no extra mapping table.
  3. Rollout: one commit, no data migration.
  4. Rollback: restore `file-language.ts`.
  5. Verification: desktop typecheck/test and `just check`.
- **Notes:** do not add a second general-purpose mapping table.
