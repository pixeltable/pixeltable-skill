# Pixeltable skill 2.15.1 review

First pass 2026-12-11 against Pixeltable 0.7.27
([release](https://github.com/pixeltable/pixeltable/releases/tag/v0.7.27)).
Re-verified 2027-01-01 against Pixeltable 0.7.28
([release](https://github.com/pixeltable/pixeltable/releases/tag/v0.7.28)).
The `pixeltable[serve]>=0.7.26` floor is unchanged.

## Verdict

Ship the text fixes. Agent-facing `pxt service update` examples still carry
`-f`. Core teaching claims still rest on [review-2.12.0.md](review-2.12.0.md)
(Pixeltable 0.7.11) and the 2.15.0 move of release behavior into `pxt guide`.

## What this version changes

- `references/safe-changes.md`: `pxt recompute` always recomputes the
  dependent columns in the table and its views (no `--no-cascade` opt-out).
  Count paid-model dependents before asking. Source:
  [pixeltable#2090](https://github.com/pixeltable/pixeltable/pull/2090),
  `pixeltable/agent_guides/tables.md` at v0.7.27
  (`recompute_columns()` also recomputes dependents in the table and its
  views; the CLI form is `pxt recompute PATH COLUMN` with `--errors-only`).
- `AGENTS.md`, `GEMINI.md`, `SKILL.md`, and the validator comment for check 9:
  `pxt service update` asks for confirmation only when it redeploys a running
  local service. A first deploy and hosted updates apply without `-f`. Keep
  `-f` in agent examples: an agent has no TTY. Source:
  [pixeltable#2047](https://github.com/pixeltable/pixeltable/pull/2047),
  `pixeltable/agent_guides/cli.md` at v0.7.27 (Confirmation and exit codes).
- `SKILL.md` "Values computed from other rows": where each row needs its
  group's value, point at `pxt guide queries` for whether this release
  computes it in the same `select()` or whether to collect the grouped query
  and look its rows up by key. Keep the ban on Python loops over `.collect()`
  and per-row `@pxt.query` calls. Source:
  [pixeltable#2101](https://github.com/pixeltable/pixeltable/pull/2101)
  (PXT-1801/PXT-1802), `pixeltable/agent_guides/queries.md` at v0.7.28.

## v0.7.28 PRs that needed no skill change

Checked `SKILL.md`, `references/*.md`, `hooks/validate_antipatterns.py`,
`agents/`, and `commands/` against the 0.7.28 agent guides. No sentence
there was made false:

- [pixeltable#2042](https://github.com/pixeltable/pixeltable/pull/2042): one
  version per upsert; revert undoes the whole upsert. The skill does not
  say how many versions an upsert creates.
- [pixeltable#2084](https://github.com/pixeltable/pixeltable/pull/2084):
  explicit `source_format` or infer from the filename. The skill does not
  describe import format detection.
- [pixeltable#2080](https://github.com/pixeltable/pixeltable/pull/2080):
  Float exported as float64. The skill says `.collect().to_pandas()` is
  export only, not a dtype.
- [pixeltable#2122](https://github.com/pixeltable/pixeltable/pull/2122):
  random ops on operational tables. Internal test tooling; not taught.
- [pixeltable#2135](https://github.com/pixeltable/pixeltable/pull/2135):
  replica mentions removed. The skill has none (`replicate` in the
  validator is the Replicate provider module).
- [pixeltable#2117](https://github.com/pixeltable/pixeltable/pull/2117) /
  [pixeltable#2020](https://github.com/pixeltable/pixeltable/pull/2020):
  TypeScript SDK. The skill's "no TypeScript" rule is about this plugin's
  hooks, not Pixeltable's SDK.

`references/conventional-design.md` still looks totals up by key when
writing a view aggregate onto a parent table. That is a join of a
`group_by()` result to another table, which `pxt guide queries` still
does that way.

## What was not re-run

The 2.12.0 isolated `pxt schema update` / `pxt service update` matrix.

## Verification

```bash
python3 scripts/validate_plugin.py       # OK: 189 checks passed (1 skill(s))
python3 tests/test_hooks.py              # 31 tests OK
python3 tests/test_validate_plugin.py    # 2 tests OK
```

Repo-wide search (excluding `reports/` and earlier `docs/review-*.md`): no
remaining `cascade` / `--no-cascade`.
