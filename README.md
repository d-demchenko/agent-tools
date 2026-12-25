# agent-tools

Skills, agents, and tools for agentic development.

## What's included

| Skill | Purpose |
| --- | --- |
| [`git-conventions`](skills/git-conventions/SKILL.md) | Rules for commit messages, commit contents, and branch names |

## Installation

### Claude Code

Run in a terminal:

```bash
claude plugin marketplace add d-demchenko/agent-tools
claude plugin install agent-tools@agent-tools
```

Or inside a session:

```
/plugin marketplace add d-demchenko/agent-tools
/plugin install agent-tools@agent-tools
```

Restart Claude Code to load the plugin. To call a skill directly, use its full name, for example `/agent-tools:git-conventions`.

To update the plugin, run these commands and restart Claude Code:

```bash
claude plugin marketplace update agent-tools
claude plugin update agent-tools@agent-tools
```
