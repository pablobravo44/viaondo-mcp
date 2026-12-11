# Viaondo MCP server

Viaondo is a branded trip-app and proposal tool for tour operators and travel agencies: the agency builds each trip in a dashboard, and every traveler gets an offline-ready trip app under the agency's own brand through a private link.

This is the public documentation of Viaondo's remote MCP server. It lets an agency owner or team member work with the agency's trips from Claude, ChatGPT, Cursor or any MCP client. The server code is not in this repository.

- **Endpoint:** `https://viaondo.com/mcp` (streamable HTTP)
- **Sign-in:** OAuth 2.0 with dynamic client registration (scopes `read` and `draft`). You need a Viaondo account: [viaondo.com](https://viaondo.com) (first live trip free).
- **Directory:** listed in the [Claude Connectors Directory](https://claude.ai/directory) and the [Official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=io.github.pablobravo44/viaondo) (`io.github.pablobravo44/viaondo`).

## Tools

| Tool | What it does | Writes? |
|---|---|---|
| `list_trips` | List and search the agency's trips | no |
| `get_trip` | A trip's draft as a structured summary: days, bookings with time zones, stays, documents, notes to confirm | no |
| `check_trip_issues` | Viaondo's deterministic Trip Check: missing travelers or contact, overlapping times, nights without a stay, time-zone and daylight-saving problems | no |
| `get_trip_engagement` | How travelers use a published trip | no |
| `get_draft_preview_link` | The dashboard link to review and publish a draft | no |
| `create_trip_draft` | Start a new draft from a plain-language brief | draft only |
| `import_booking_text` | Import pasted booking text (confirmation emails, itineraries, PNRs) into a draft | draft only |
| `translate_trip_draft` | Translate a draft into another of Viaondo's ten languages, as a copy | draft only |

The connector can never publish a trip or contact travelers: nothing reaches a traveler until a person publishes it in the Viaondo dashboard.

## Install

**Claude (claude.ai, Desktop, Mobile):** Settings → Connectors → find **Viaondo** in the directory, or *Add custom connector* with `https://viaondo.com/mcp`, then sign in.

**Claude Code:**

```bash
claude mcp add --transport http viaondo https://viaondo.com/mcp
```

**ChatGPT (developer mode / connectors):** Settings → Connectors → Create → MCP server URL `https://viaondo.com/mcp`, authentication OAuth.

**Cursor** (`~/.cursor/mcp.json` or `.cursor/mcp.json`):

```json
{
  "mcpServers": {
    "viaondo": { "url": "https://viaondo.com/mcp" }
  }
}
```

## Links

- Website: https://viaondo.com · For AI assistants: https://viaondo.com/what-is-viaondo
- Privacy: https://viaondo.com/legal/privacy · Support: info@viaondo.com
- Built by [Pablo Bravo](https://pablobravo44.dev/)
