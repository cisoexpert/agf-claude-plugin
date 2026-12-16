# AGF: security controls for AI agents (agentic AI governance)

<img src="plugins/agf/.claude-plugin/icon.png" alt="AGF icon" width="96" align="right">

Securing or governing **AI agents**? Look up the **CISO Expert Agent Governance Framework (AGF)**, a control set built for agentic AI, from inside Claude: controls, baselines and how controls relate. The plugin connects Claude to the read-only server at `https://mcp.agfcontrols.com/mcp`. Nothing is installed locally, and the server has no write tools.

**What is AGF?** A framework of controls (free for internal use) for governing AI agents: who approved them, what they can reach, where they run, what leaves them, and how people see and stop them. It is organised into six functions (Govern, The agent, Access, Environment, Effects, Oversight) with Low, Moderate and High baselines. Read it at https://cisoexpert.com/frameworks/agent-governance.

**Setup guide for every client** (Claude Code, the Claude app, Cursor, VS Code and others): https://cisoexpert.com/frameworks/agent-governance/mcp

## Install

```
/plugin install agf-controls --marketplace cisoexpert/agf-claude-plugin
```

On older Claude Code versions:

```
/plugin marketplace add cisoexpert/agf-claude-plugin
/plugin install agf-controls@cisoexpert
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

The server logs each call (tool name, arguments shortened to 200 characters, timing, errors) to count use and spot misuse. For normal calls it doesn't store your IP address; the source is a salted hash. Calls that look like attacks (prompt injection, unknown tools, malformed or oversized requests) keep the IP address for up to 90 days and may be shared as threat indicators. Don't put confidential information in queries. Full details: https://cisoexpert.com/frameworks/agent-governance/license/mcp

## Licence and support

- **Plugin files** in this repository: MIT (see `LICENSE`), except the icon.
- **AGF content** served by the server: © 2026 David O'Neil (CISO Expert), under the AGF Community License 1.0. The licence is printed on every response and published at https://cisoexpert.com/frameworks/agent-governance/license.
- **Names and icon:** "AGF", "CISO Expert Agent Governance Framework", "CISO Expert" and the AGF icon are not covered by the MIT licence. Their use is governed by the AGF trademark policy: https://cisoexpert.com/frameworks/agent-governance/license/trademarks

Questions: license@cisoexpert.com.
