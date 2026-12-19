# UML Forge MCP Connector

<!-- mcp-name: io.github.dave1362/umlforge -->

**Architecture intelligence, security analysis, and living documentation, inside your coding agent.**

[UML Forge](https://umlforge.dev) gives Claude Code, Cursor, Windsurf and any other
MCP client **15 tools**: 13 diagram tools, a tool that picks the right one for you
(`umlforge_suggest`), and a tool that fetches long-running results
(`umlforge_get_result`). They turn a codebase, a schema or a plain-English
description into UML and architecture diagrams in Mermaid, with optional written
analysis reports.

This package is a thin connector: each tool forwards its call to the UML Forge API,
which does the generation. You need an API key to use it.

---

## Quick start

The connector is published on PyPI as `umlforge`. Run it with `uvx`, with nothing to
install first:

```bash
uvx umlforge
```

Or install it yourself:

```bash
pip install umlforge
umlforge
```

Requires Python 3.11 or newer. Get a free API key at [umlforge.dev](https://umlforge.dev).

### Claude Code

Add this to `.mcp.json` in your workspace root:

```json
{
  "mcpServers": {
    "umlforge": {
      "command": "uvx",
      "args": ["umlforge"],
      "env": { "UMLFORGE_API_KEY": "uf_live_your_key_here" }
    }
  }
}
```

### Cursor, Windsurf and other MCP clients

Add the same block to your client's MCP settings.

---

## Configuration

Set these in the `env` block of your MCP configuration.

| Variable | Required | Default | What it does |
|---|---|---|---|
| `UMLFORGE_API_KEY` | Yes | none | Your UML Forge API key. Without it the server still starts, and tools reply with setup steps. |
| `UMLFORGE_WAIT_SECONDS` | No | `45` | How long a tool waits for a diagram before handing back a job id (5 to 200). Raise it if your client allows long tool calls. |
| `UMLFORGE_GUIDED_MODE` | No | `false` | Set to `true` to have the tool ask you three clarifying questions before generating (Pro plan). Your client must support MCP elicitation. |
| `UMLFORGE_API_BASE_URL` | No | `https://api.umlforge.dev` | The UML Forge API the connector talks to. |

### Config file (alternative)

If `UMLFORGE_API_KEY` is not set, the connector reads `~/.umlforge/config.toml`:

```toml
api_key      = "uf_live_your_key_here"
api_base_url = "https://api.umlforge.dev"   # optional
guided_mode  = false                         # optional, Pro plan
```

Environment variables win over the config file.

---

## Tools (15)

| Tool | What it does |
|------|-------------|
| `umlforge_suggest` | **Start here.** Describe your goal in plain English and get the right tool with a ready-to-run call |
| `umlforge_reverse_engineer` | Class, sequence and state diagrams from pasted code or a GitHub URL (private repos with a token) |
| `umlforge_api_sequence` | Sequence diagrams for request flows across services |
| `umlforge_erd_schema` | Entity-relationship diagrams from domain descriptions or SQL schemas |
| `umlforge_state_machine` | State diagrams from entity lifecycles and business rules |
| `umlforge_frontend_components` | Component hierarchy and interaction diagrams for UI features |
| `umlforge_deployment` | Infrastructure and CI/CD pipeline diagrams |
| `umlforge_threat_model` | STRIDE threat model and attack surface diagram |
| `umlforge_event_driven` | Event flow and pub/sub architecture diagrams |
| `umlforge_ai_agent` | Agent topology and tool-call flow diagrams for LLM pipelines |
| `umlforge_stakeholder_arch` | C4 context diagrams for investors, CTOs and non-technical stakeholders |
| `umlforge_living_docs` | Update existing diagrams to reflect sprint or PR changes |
| `umlforge_onboarding` | Day-one knowledge-transfer package for new team members |
| `umlforge_legacy_migration` | Legacy structure and target architecture diagrams, plus a 6-phase migration roadmap from COBOL, Fortran, ABAP, RPG and other legacy languages |
| `umlforge_get_result` | Fetch a diagram that was still generating (see *Long-running generations*) |

### Written reports

All 13 diagram tools take `report_mode`:

- `report_mode=True` adds a written analysis report to the diagram (Pro, Team and Enterprise plans).
- `report_mode=False` returns diagrams only.
- Leave it unset to follow the saved preference on your umlforge.dev dashboard.

---

## Long-running generations

A detailed diagram can take a minute or two, and some MCP clients cancel a tool call
after about 60 seconds. So each tool waits up to 45 seconds, sending progress updates
while it waits. If the diagram is still generating, the tool replies with a job id,
and `umlforge_get_result` fetches it when it is ready. Results are kept for one hour.
Clients with longer timeouts can raise the wait with `UMLFORGE_WAIT_SECONDS`.

---

## Usage examples

Ask your agent in plain English, for example:

- "Use UML Forge to reverse-engineer github.com/pallets/flask and give me an architecture report."
- "Show how our Order entity moves through states."
- "Diagram our Kafka event flow between the Order, Inventory and Notification services."
- "Run a STRIDE threat model on our payments API."
- "My sprint changed the auth service, so update the existing diagrams."

Not sure which tool fits? Ask for `umlforge_suggest` with your goal.

---

## Requirements

- Python 3.11+
- An API key from [umlforge.dev](https://umlforge.dev) (free tier available)

## Licence

MIT. See [LICENSE](LICENSE).
