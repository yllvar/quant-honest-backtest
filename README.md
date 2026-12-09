# honest-backtest — Claude skill

Audit and build backtests against the 12 pitfalls + pre-flight checklist; net/gross, full/hold-out verdicts.

A Claude Agent Skill: `SKILL.md` instructions plus bundled references
(and, for code skills, runnable Python). Built by the skill factory from the
cleaned course repo; see `NOTICE` for source attribution and licences.

## Install

```bash
git clone https://github.com/<github-owner>/quant-honest-backtest.git ~/.claude/skills/honest-backtest
```

Or copy this directory into a project's `.claude/skills/honest-backtest/`.

## Use

Ask Claude for the task in `SKILL.md`'s description (e.g. "Audit and build backtests against the 12 pitfalls + pre-flight checklist; net/gross, full/hold-out verdicts."), or
invoke it directly as `/honest-backtest` in Claude Code.

## Layout

- `SKILL.md` — trigger description + workflow (read when the skill fires)
- `references/` — detailed material, loaded on demand
- `scripts/` — runnable code (code skills only); `--synthetic` runs offline
- `assets/` — templates (when present)
- `evals/` — trigger and task test cases

## Licence

Code: MIT. Prose: CC BY 4.0. See `LICENSE.md` and `NOTICE`.
Educational only, not financial advice.
