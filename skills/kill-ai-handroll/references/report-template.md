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
- **Why it fits:** behavior, license, maintenance, compatibility
- **Migration surface:** files, public types, contracts, persisted data
- **Recommendation:** `replace` | `wrap` | `keep` | `delete` | `needs-adr`
- **Effort:** small | medium | large
- **Risk:** behavior / compatibility / security / bundle / migration
- **Confidence:** high | medium | low
- **Verification:** tests or commands that should prove the change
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
- **Why it fits:** same editor stack; lazy language loading; covered by the CodeMirror project.
- **Migration surface:** one editor component; no persisted data.
- **Recommendation:** `replace`
- **Effort:** small
- **Risk:** behavior for unknown extensions must stay null/plain text.
- **Confidence:** high
- **Verification:** open representative files; add a test for unknown and mixed-case extensions.
- **Notes:** do not add a second mapping table around `matchFilename`.
