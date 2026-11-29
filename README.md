# Agent Skills

Reusable skills for coding agents that stop plausible-looking, home-made implementations from slipping into production.

These are Markdown-only skills. No scripts, no hidden runtime.

## Skills

| Skill | What it does |
| --- | --- |
| [`kill-ai-handroll`](skills/kill-ai-handroll/SKILL.md) | Audit code for hand-rolled versions of standard library, platform, or mature dependency capabilities; report prioritized replace/wrap/keep/delete plans |

## Install

```bash
npx skills add suj1e/agent-skills --skill kill-ai-handroll
```

Or install every skill in this repository:

```bash
npx skills add suj1e/agent-skills --all
```

## Use

Ask the agent to audit a scope:

```text
Use kill-ai-handroll to audit apps/desktop/src/renderer/src/features/files.
```

```text
Use kill-ai-handroll on this diff before merge.
```

The default is **audit-only**. The skill reports evidence and a remediation plan; it changes code only after a finding is selected.

## Why

Agents are good at producing code that looks finished. They are less reliable at asking:

- Does the standard library already do this?
- Is there a platform API for this?
- Is a mature dependency already installed?
- Is this mapping going to grow forever?
- Is this the kind of code that needs a library, or just business glue?

`kill-ai-handroll` makes those questions explicit, produces a ranked report, and proposes a concrete guard when the same class of problem keeps recurring.

## Contributing

Add one skill per directory under `skills/`. Each skill needs a `SKILL.md` with `name` and `description` frontmatter, plus optional Markdown references. Keep executable logic out of this repository unless the skill genuinely needs it.

## License

MIT. See [LICENSE](LICENSE).
