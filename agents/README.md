# Agents

Each subagent is a Markdown file with frontmatter:

```markdown
---
name: my-agent
description: When to delegate to this agent.
tools: Read, Grep, Bash
---

System prompt for the agent...
```

Install by copying or symlinking into `~/.claude/agents/`.
