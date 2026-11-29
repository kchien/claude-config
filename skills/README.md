# Skills

Each skill is a folder containing a `SKILL.md`:

```markdown
---
name: my-skill
description: When Claude should use this skill (this is what triggers it).
---

Instructions for Claude...
```

Extra files (scripts, references) can sit alongside `SKILL.md`. Install with `ln -s "$PWD/<name>" ~/.claude/skills/<name>`.
