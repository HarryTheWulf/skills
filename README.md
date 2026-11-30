# skills

Personal [Claude Code](https://docs.claude.com/en/docs/claude-code) skills.

## Skills

| Skill | Description |
| --- | --- |
| [`prove-acceptance-criteria`](prove-acceptance-criteria/SKILL.md) | Prove each acceptance criterion on an issue against the checked-out branch, tick the proven ones on the tracker, report the proof. Invoke manually with `/prove-acceptance-criteria [issue number]`. |
| [`tidy-history`](tidy-history/SKILL.md) | Rewrite a branch's commits so each change lands once, in its final form. Invoke with `/tidy-history [branch or issue]`, or let Claude invoke it when a task fits. |

## Install

Clone into your user skills folder so every skill is available in all projects:

```sh
git clone https://github.com/HarryTheWulf/skills.git ~/.claude/skills
```

Or copy a single skill folder into `~/.claude/skills/` (user-wide) or `.claude/skills/` (per project).
