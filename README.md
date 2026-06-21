# slash-repo

Public collection of Claude Code skills (slash commands) by Mariano215.

Install any skill by copying its folder into `~/.claude/skills/`.

## Skills

| Skill | Trigger | What it does |
|---|---|---|
| [repro](skills/repro/SKILL.md) | `/repro` | Bounded iterative loop: parse a natural-language task, run it up to N times, report per-iteration findings |

## Usage

Copy the skill folder you want:

```sh
cp -r skills/repro ~/.claude/skills/
```

Then in Claude Code:

```
/repro review all code for hardcoded test data — at most 3 times
```

## Contributing

PRs welcome. Each skill lives in `skills/<name>/SKILL.md`.
