# Pixeltable skill 2.15.1 review

Reviewed 2026-12-11 against Pixeltable 0.7.27
([release](https://github.com/pixeltable/pixeltable/releases/tag/v0.7.27)).
Scope is two teaching corrections after that release. The
`pixeltable[serve]>=0.7.26` floor is unchanged: both statements also hold
on 0.7.26.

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
