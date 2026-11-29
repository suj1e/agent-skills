# Hand-roll taxonomy

This is a candidate taxonomy, not a ban list. The question is always whether an existing capability fits the project's behavior and constraints.

## Mandatory candidates

Investigate when the code implements one of these without a strong reason:

### Formats and parsers

- Markdown, YAML, TOML, JSON5, JSONC, CSV, XML.
- URL/query-string parsing, path normalization, glob matching.
- Shell argument parsing, environment expansion, `PATH` handling.
- Date/time parsing, time zones, locale formatting.
- Diffing, patch generation, syntax highlighting, tokenization, code fences.
- Image metadata, MIME detection, archive handling, compression.

### Security and correctness

- Random IDs, tokens, nonces, hashes, encryption, signatures.
- Path traversal checks, permission checks, sandbox boundaries.
- HTML sanitization, URL allowlists, secret redaction.
- Retry/backoff and cancellation where duplicated or timing-sensitive.

### Browser and platform behavior

- Focus traps, dialogs, popovers, click-outside, escape handling, keyboard navigation.
- Drag and drop, virtualized lists, scroll locking, intersection observation.
- Clipboard, notifications, file pickers, downloads, protocol handlers.
- Resize observation, media queries, animation lifecycle.

### Coverage that will grow

- File extension to icon/language/MIME mappings.
- Provider or model catalogs.
- Command palettes, fuzzy search, sorting/collation.
- Locale strings and plural rules.

### Already-installed capability

- The repository already has a dependency that solves it.
- Two feature modules contain near-identical logic.
- A public helper already exists but the new code bypasses it.
- A package exposes a utility that is reimplemented locally.

## Soft candidates

These need more evidence:

- `format*`, `parse*`, `validate*`, `normalize*`, `create*`, `with*` utilities with branching or edge-case handling.
- A type-switch or extension-switch repeated in more than one place.
- Code comments such as "simple parser", "lightweight implementation", or "copy of".
- A helper with no tests but several call sites.
- A dependency already in `package.json` or `go.mod` that is imported nowhere.
- A file with many tests that mostly re-test standard behavior.

Do not treat a name or a regex hit as a finding. Read the implementation and its callers.

## Usually keep

These are often justified even when a library exists:

- Business policy: approval modes, session status, product-specific error mapping.
- A stable adapter around a library or platform API.
- A small conversion with no standards, security, or cross-platform surface.
- Startup-critical code that must not pull a large dependency into the initial bundle.
- A deliberately narrow feature module with one caller and no repeated logic.
- Wire/protocol types that are generated or owned by the product contract.

A short function can still be wrong. A long function can still be the right amount of local code. Length is not the criterion.

## Signals by language

### TypeScript / JavaScript

- Object literals mapping extensions or file types to components/strings.
- `split(".")`, `lastIndexOf(".")`, or `startsWith(".")` used for dialect detection.
- Hand-written month/day/relative-time arrays.
- `Math.random().toString(36)` or custom integer IDs.
- `addEventListener("keydown")` implementing modal focus behavior.
- `document.querySelector` plus manual outside-click handling.
- `new Function`, custom template parsing, custom expression evaluation.
- Manual byte/plural/number formatting.
- A React component that implements behavior Radix/shadcn already owns.
- `dangerouslySetInnerHTML` with a home-made sanitizer.

### Go

- Hand-written YAML/TOML/CSV/markdown handling.
- Custom retry/backoff where an existing internal helper exists.
- Manual path cleaning or archive extraction.
- Custom random token generation instead of `crypto/rand`.
- Hand-written state machines with duplicated transition tables.
- A parser whose branches mirror an existing library's API.

## Signals from the repository

- Dependency exists but is imported nowhere.
- Two features have the same helper under different names.
- A utility file was added shortly after a dependency was added.
- A generated file was copied and then edited by hand.
- Tests assert exact formatting that a standard formatter owns.
- A `TODO: replace with library` comment with no issue.

## False-positive boundaries

Do not report:

- A deliberate protocol DTO or generated-type adapter.
- A three-line business conversion.
- A UI wrapper that enforces accessibility or product policy around a library.
- A mapping explicitly required by a contract, even if a generic library exists.
- A local fallback that is only used when an optional dependency is unavailable, if the fallback is tested.

When in doubt, classify as `candidate`, not `confirmed`.
