# Scan queries

These are starting points, not a scanner. Run the relevant queries with the repository's search tool (`rg`, `git grep`, editor search, or the agent's search tool), then read the hits and their call sites.

Record what you scanned and what you skipped. A query with no hits does not prove absence.

## 1. Scope and manifests

```bash
git diff --stat
git diff --name-only <base>...HEAD

rg --files -g 'package.json' -g 'go.mod' -g 'pnpm-lock.yaml' -g 'go.sum'
```

Look for dependencies that already cover the suspicious domain. Check whether they are actually imported.

## 2. File/type maps

```text
(file|icon|language|mime|extension).{0,40}(map|table|record|dict|list)
(FILE|EXT|LANGUAGE|ICON|MIME)_[A-Z_]+
(lastIndexOf|split)\(["']\.["']\)
startsWith\(["']\.["']\)
```

TypeScript object literals with extension keys are stronger evidence than a single string check. Read the mapping and its callers.

## 3. Parsers and formatters

```text
(split|match|replace).{0,80}(```|yaml|toml|csv|query|url)
(new Date|getMonth|getHours|toLocaleDateString|toLocaleTimeString)
(Math\.random|randomBytes|randomUUID|toString\(36\))
(parse|format|normalize).{0,40}(date|time|size|byte|plural|duration)
```

Also search for large regexes that recognize a standard format, and for functions with many branches over a finite grammar.

## 4. UI behavior

```text
addEventListener\(["'](keydown|mousedown|click|touchstart)
(document|window)\.(querySelector|addEventListener).{0,80}(focus|outside|modal)
(<dialog|createPortal|role=["']dialog["'])
(focus|tabIndex|aria-modal|aria-expanded)
(drag|drop|pointer|intersection|resize).{0,40}(start|move|end|observer)
```

A raw DOM hit is only a candidate. Check whether the project's shadcn/Radix composition already provides the behavior.

## 5. IPC, security, and external boundaries

```text
(eval|new Function|innerHTML|dangerouslySetInnerHTML)
(path|filepath).{0,40}(clean|resolve|join|traverse)
(crypto|random|token|nonce|hash|sign).{0,40}(rand|create|generate)
```

Read the boundary and its tests. Do not recommend a library that changes trust or permission semantics without an explicit plan.

## 6. Duplicate capability inside the repository

```text
rg -n "<candidate function name>" apps packages src
rg -n "<near-duplicate behavior>" .
```

Search for the behavior, not just the name. A duplicate may use different types or naming.

## 7. Dependencies that are installed but unused

```bash
rg -n '"(@codemirror|shiki|streamdown|vscode-icons|iconify|date-fns|zod|yaml|toml|micromatch)' package.json
rg -n 'from ["'\'']<package>' <source roots>
```

If a dependency is present only for another subsystem, say so; do not assume it is available to the current runtime.

## 8. Verify a candidate library

Use primary sources before recommending:

- Official documentation for the version in use.
- Official source code, tests, changelog, or release notes when behavior matters.
- Package metadata: license, latest official version, release cadence, maintenance.
- Adoption signals: downloads/stars, with the caveat that they are supporting evidence.
- Compare against stdlib/platform/existing dependency and keep.
- Record the version/tag/commit and access date in the finding.
- Security advisories and dependency tree.
- Compatibility with the project's React/Electron/Go versions.
- Bundle/runtime cost for the target surface.

Useful starting points:

```bash
npm view <package> version time.modified license dist.unpackedSize
go list -m -versions <module>
gh repo view <owner>/<repo> --json stargazerCount,updatedAt,licenseInfo
```

Stars and downloads are supporting evidence. A low-adoption package can be correct; say that risk explicitly.

## 9. Evidence checklist

For every hit selected for the report:

- [ ] Read the implementation, not only the search snippet.
- [ ] Find at least one caller or confirm it is dead.
- [ ] Check tests and failure behavior.
- [ ] Check for an existing dependency or internal helper.
- [ ] Check official documentation and, where behavior matters, official source code/tests for the proposed replacement.
- [ ] Record the version/tag/commit and access date.
- [ ] Record what was not verified.
