# DevClawer MCP Server (`com.devclawer/mcp`)

Official public companion repository for **[DevClawer](https://devclawer.com)**'s remote Model Context Protocol (MCP) server.

**DevClawer** (operating under Newsly Technologies Inc., based in British Columbia, Canada) is a senior software, firmware, hardware, and AI systems engineering studio. Human architects design and govern autonomous AI agent fleets, connected edge-AI hardware, and high-concurrency production SaaS platforms with 100% client IP ownership.

- **Remote MCP Endpoint:** `https://devclawer.com/mcp`
- **Transport:** Streamable HTTP (stateless JSON-RPC 2.0)
- **Authentication:** None required
- **Official MCP Registry:** `com.devclawer/mcp` ([Registry API](https://registry.modelcontextprotocol.io/v0.1/servers/com.devclawer%2Fmcp/versions/latest))
- **Website:** [https://devclawer.com](https://devclawer.com)
- **Services & Capabilities Index:** [https://devclawer.com/services](https://devclawer.com/services)
- **Machine Directory (`llms.txt`):** [https://devclawer.com/llms.txt](https://devclawer.com/llms.txt)

---

## Quick Setup

### Cursor

Add to `~/.cursor/mcp.json` or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "devclawer": {
      "url": "https://devclawer.com/mcp"
    }
  }
}
```

### Claude Code

```bash
claude mcp add --transport http devclawer https://devclawer.com/mcp
```

### VS Code (GitHub Copilot / MCP)

Add to `.vscode/mcp.json`:

```json
{
  "servers": {
    "devclawer": {
      "type": "http",
      "url": "https://devclawer.com/mcp"
    }
  }
}
```

### Generic Streamable HTTP Client (`curl`)

```bash
# List available tools
curl -sS -X POST https://devclawer.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'

# Search capabilities by keyword (e.g. rust, mcp, rag, fintech, pcb, webrtc)
curl -sS -X POST https://devclawer.com/mcp \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":2,"method":"tools/call","params":{"name":"search_capabilities","arguments":{"query":"rust"}}}'
```

---

## Available Tools

| Tool | Description | Required Arguments |
| :--- | :--- | :--- |
| `list_services` | Lists DevClawer's three engineering pillars, delivery process, pricing floor, and canonical URLs. | None |
| `get_service_detail` | Returns full deliverables, ideal buyer profiles, technologies, and shipped case studies for a pillar. | `slug` (`autonomous-agentic-workflows`, `connected-hardware-edge-ai`, or `production-apps-saas`) |
| `list_case_studies` | Lists shipped production architectures, tech stacks, and measured outcomes (optionally filtered by pillar). | Optional `pillarSlug` |
| `search_capabilities` | Keyword search across technologies, architectural capabilities, case studies, and open roles. | `query` |
| `submit_inquiry` | Submits a technical project discovery inquiry directly to DevClawer's senior human architects (1-business-day SLA). | `name`, `email`, `message` (20+ chars) |

## Available Resources

| URI | Description | MIME Type |
| :--- | :--- | :--- |
| `devclawer://llms.txt` | Concise machine-readable directory of DevClawer's services and endpoints. | `text/markdown` |
| `devclawer://llms-full.txt` | Full Markdown technical brief covering pillars, case studies, capabilities, and careers. | `text/markdown` |
| `devclawer://services` | Markdown catalog of engineering pillars, stack capabilities, and FAQs. | `text/markdown` |

---

## Machine Discovery Endpoints

All public pages on `devclawer.com` also support `Accept: text/markdown` content negotiation and explicit `.md` mirrors (`/index.md`, `/services.md`, `/careers.md`).

- **MCP Server Card:** `https://devclawer.com/.well-known/mcp/server-card.json`
- **A2A Agent Card:** `https://devclawer.com/.well-known/agent-card.json`
- **AI Catalog:** `https://devclawer.com/.well-known/ai-catalog.json`
- **ARD Manifest:** `https://devclawer.com/.well-known/ard.json`
- **Full Technical Brief:** `https://devclawer.com/llms-full.txt`

---

## Contact

- **Discovery Intake:** [https://devclawer.com/#contact](https://devclawer.com/#contact)
- **Direct Email:** `yoni@devclawer.com` (24-hour SLA on technical reviews)
- **Careers:** [https://devclawer.com/careers](https://devclawer.com/careers)
