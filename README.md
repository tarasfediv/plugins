<p align="center"><img src="assets/logo.png" width="96" alt=""></p>

<h1 align="center">Claude Code plugins</h1>

A small marketplace of Claude Code plugins.

## Install

```
/plugin marketplace add tarasfediv/plugins
/plugin install tarasfediv-dev@tarasfediv
```

## Plugins

### tarasfediv-dev

| Skill | Command | What it does |
|-------|---------|--------------|
| [estimate](plugins/tarasfediv-dev/skills/estimate/SKILL.md) | `/estimate [ticket] [context]` | Realistic Redmine or Jira ticket estimate by a senior engineer who knows the project and works with an AI assistant: task breakdown, risks, and a risk-adjusted total. Read-only. |

## Privacy

These plugins collect, store and send no data. They have no servers, MCP servers or hooks.
Skills run inside your own Claude Code session and read only what you give them: the ticket
(through your own Redmine or Jira tools, or pasted text) and your local repositories.
Their output stays in your session. Your use of Claude itself is covered by Anthropic's privacy policy.
