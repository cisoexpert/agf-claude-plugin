# AGF controls for Claude Code

Look up the **CISO Expert Agent Governance Framework (AGF)** from inside Claude Code: controls, baselines and how controls relate. The plugin connects Claude to the read-only server at `https://mcp.agfcontrols.com/mcp`. Nothing is installed locally, and the server has no write tools.

## Install

```
/plugin install agf --marketplace davidmoneil/agf-claude-plugin
```

On older Claude Code versions:

```
/plugin marketplace add davidmoneil/agf-claude-plugin
/plugin install agf@agf-controls
```

Without the plugin, add the server directly:

```
claude mcp add --transport http agf https://mcp.agfcontrols.com/mcp
```

## What you can ask

- "Which AGF controls cover a kill switch for agents?"
- "Show me OV.CN-01" (sloppy ids like `ov cn 1` work, and old ids point to where they moved)
- "What does the Moderate baseline require?"
- "How does AC.TL-05 relate to other controls?"
- "What changed in AGF 1.1?"

## Tools

| Tool | What it does |
|---|---|
| `search_controls` | Search controls by topic |
| `get_control` | One control by id: outcome, evidence, baseline, examples |
| `get_related` | How a control relates to others |
| `get_baseline` | Controls required at Low, Moderate or High |
| `list_structure` | Functions, categories and principles |
| `get_version` | Current version and what changed |

All tools are read-only.

## Privacy

The server logs each call (tool name, arguments shortened to 200 characters, timing, errors) to count use and spot misuse. It doesn't store IP addresses; the source is a salted hash. Don't put confidential information in queries.

## Licence and support

AGF content is © 2026 David O'Neil (CISO Expert). The licence is printed on every response and published at https://cisoexpert.com/frameworks/agent-governance. Questions: license@cisoexpert.com.
