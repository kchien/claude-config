# claude-config

My personal [Claude Code](https://claude.com/claude-code) settings, plus a growing catalog of skills, agents, and slash commands.

## Contents

| Path | What it is |
|------|------------|
| `CLAUDE.md` | Global instructions loaded into every session |
| `settings.json` | User settings: model, permission mode, skill toggles, hooks |
| `skills/` | Custom skills (`<name>/SKILL.md`) |
| `agents/` | Custom subagents (`<name>.md`) |
| `commands/` | Custom slash commands (`<name>.md`) |

## Install

Copy (or symlink) whatever you want into `~/.claude/`:

```sh
cp CLAUDE.md ~/.claude/CLAUDE.md
ln -s "$PWD/skills/<name>" ~/.claude/skills/<name>
```

Merge `settings.json` by hand rather than overwriting your own.

### Notes

- The hooks call iTerm2's `cc-status` utility (symlinked at `~/.config/iterm2/cc-status`) to show Claude's status in the tab. Drop the `hooks` block if you don't use iTerm2.
- `permissions.defaultMode: "auto"` lets Claude run without prompting for most actions. Change it if you'd rather approve each one.
