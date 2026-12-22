# ToolkitFun (`toolkit.fun`) — Hosted MCP Server & Turnkey Document Solutions

[![Website](https://img.shields.io/badge/Website-toolkit.fun-0f172a)](https://toolkit.fun/document-to-markdown)
[![CN Mirror](https://img.shields.io/badge/China_Mirror-cn.toolkit.fun-1e40af)](https://cn.toolkit.fun/document-to-markdown)
[![Claude Connectors Directory](https://img.shields.io/badge/Claude-Connectors_Directory-d97757)](https://claude.ai/directory/connectors/toolkitfun-document-to-markdown)
[![MCP Server Card](https://img.shields.io/badge/MCP-Server_Card-10b981)](https://toolkit.fun/.well-known/mcp/server-card.json)
[![ToolkitFun MCP connector](https://glama.ai/mcp/connectors/io.github.x2v-co/toolkit-fun/badges/score.svg)](https://glama.ai/mcp/connectors/io.github.x2v-co/toolkit-fun)
[![Toolkit Fun on AI Agents Listing](https://aiagentslisting.com/toolkit-fun/badge.svg?claim=0280518f04a0a641a789392310e55bf0)](https://aiagentslisting.com/mcp/toolkit-fun)

Turnkey **Document & Web-to-AI Solutions** and a **Hosted Streamable HTTP MCP Server** (supporting **OAuth 2.1 + PKCE + DCR / CIMD** as well as static Bearer API tokens) for Claude, Cursor, Windsurf, Glama, and custom AI agents.

> Looking to estimate LLM, OCR & MCP token costs across 30+ providers? See our sister project **[aiplans.dev](https://aiplans.dev)** ([github.com/x2v-co/aiplans](https://github.com/x2v-co/aiplans)).

---

## Live Document Solutions & Endpoints

| Surface | Global | China Direct |
| :--- | :--- | :--- |
| **Solutions Hub (All 5 Solutions)** | https://toolkit.fun/en/solutions | https://cn.toolkit.fun/solutions |
| **1. Document to Markdown (PDF / Office / URL)** | https://toolkit.fun/document-to-markdown | https://cn.toolkit.fun/document-to-markdown |
| **2. Fillable PDF Form Builder** | https://toolkit.fun/en/solutions/documents/fillable-pdf | https://cn.toolkit.fun/solutions/documents/fillable-pdf |
| **3. PDF Table & Invoice to Excel / CSV** | https://toolkit.fun/en/solutions/documents/pdf-to-excel | https://cn.toolkit.fun/solutions/documents/pdf-to-excel |
| **4. Batch Fillable PDF Mail Merge (CSV → ZIP)** | https://toolkit.fun/en/solutions/documents/pdf-batch-fill | https://cn.toolkit.fun/solutions/documents/pdf-batch-fill |
| **5. Web & Docs to AI Knowledge Base (URL → Markdown ZIP)** | https://toolkit.fun/en/solutions/documents/web-to-markdown | https://cn.toolkit.fun/solutions/documents/web-to-markdown |
| **MCP Endpoint (Streamable HTTP)** | `https://toolkit.fun/mcp?mode=both` | `https://cn.toolkit.fun/mcp?mode=both` |
| **MCP Server Card (Discovery JSON)** | https://toolkit.fun/.well-known/mcp/server-card.json | https://cn.toolkit.fun/.well-known/mcp/server-card.json |
| **OAuth 2.1 Metadata (RFC 9728 / RFC 8414)** | https://toolkit.fun/.well-known/oauth-protected-resource · https://toolkit.fun/.well-known/oauth-authorization-server | https://cn.toolkit.fun/.well-known/oauth-protected-resource |
| **Agent Skill & llms.txt** | https://toolkit.fun/SKILL.md · https://toolkit.fun/llms.txt | https://cn.toolkit.fun/SKILL.md |

---

## Quick Start: Connect via MCP (Claude / Cursor / Windsurf / Glama)

### Option A: Zero-Config OAuth 2.1 (Recommended for Claude & Modern MCP Clients)

Simply add the remote Streamable HTTP URL — no manual token copying required:

- **Dedicated Document-to-Markdown URL (Recommended for Claude / focused connectors)**: `https://toolkit.fun/mcp/doc` — Official MCP Registry `io.github.x2v-co/toolkit-fun` · **[Claude Connectors Directory](https://claude.ai/directory/connectors/toolkitfun-document-to-markdown)** (strictly exposes `document_to_markdown` & `document_to_markdown_status`; RFC 9728 metadata at `/.well-known/oauth-protected-resource/mcp/doc`)
- **Dedicated PDF-to-Excel URL**: `https://toolkit.fun/mcp/excel` — Official MCP Registry `io.github.x2v-co/toolkit-fun-pdf-to-excel` (strictly exposes `pdf_to_excel` for Base64 or public PDF URLs → structured JSON, formula-safe CSV, or multi-sheet `.xlsx` Base64; RFC 9728 metadata at `/.well-known/oauth-protected-resource/mcp/excel`)
- **Dedicated Web-to-Markdown URL**: `https://toolkit.fun/mcp/web` — Official MCP Registry `io.github.x2v-co/toolkit-fun-web-to-markdown` (strictly exposes `web_to_markdown` for 1–20 public URLs → clean AI Markdown, YAML frontmatter, or RAG ZIP; RFC 9728 metadata at `/.well-known/oauth-protected-resource/mcp/web`)
- **Full Catalog URL**: `https://toolkit.fun/mcp?mode=both`
- Supports **MCP Authorization (2025-06-18)** with **OAuth 2.1 + PKCE (S256)**, **Dynamic Client Registration (RFC 7591)**, **Client ID Metadata Documents (CIMD)**, Refresh Token Rotation, and `/oauth/revoke` (RFC 7009).

### Option B: Static Bearer API Token (CLI / CI / Custom Agents)

1. Generate an API token at **[toolkit.fun/app#api](https://toolkit.fun/app#api)** (or `cn.toolkit.fun/app#api`).
2. Add the hosted Streamable HTTP MCP server to your client config:

```json
{
  "mcpServers": {
    "toolkitfun": {
      "type": "http",
      "url": "https://toolkit.fun/mcp?mode=both",
      "headers": {
        "Authorization": "Bearer <YOUR_API_TOKEN>"
      }
    }
  }
}
```

### Exposed MCP Tools

- **`document_to_markdown`**: Convert PDF, Word (DOC/DOCX), PowerPoint (PPT/PPTX), Excel/CSV, ODT/ODS/ODP, RTF, EPUB, or public web URLs into clean Markdown. Supports `quality: "standard"` (all plans) and `quality: "high"` (Pro+ coordinate-aware PDF table reconstruction, two-column reading order, header/footer stripping & scanned PDF OCR).
- **`document_to_markdown_status`**: Poll an async conversion job by `jobId` (strictly scoped to the authenticated caller).
- **`pdf_to_excel`**: Extract structured tables from PDF financial reports, invoices, and bank statements (via Base64 bytes or a public http/https PDF URL with DNS-pinned SSRF protection) into JSON rows, formula-safe CSV, or a multi-sheet `.xlsx` workbook (Base64). Supports Pro+ scanned PDF OCR (`quality: "high"`) and automatic quota refund on zero-table scans.
- **`web_to_markdown`**: Batch-fetch 1–20 public web pages or technical documentation URLs (DNS-pinned SSRF protection), strip boilerplate into clean Markdown with optional YAML frontmatter and token-savings metrics, and return structured JSON, combined Markdown, or a RAG knowledge-base ZIP (`INDEX.md` + `manifest.json` + pages).
- **`search_tools` / `get_tool` / `run_tool` / `balance`**: Meta-tools for discovering, inspecting, and invoking runnable developer tools plus checking plan quota.

---

## Key Capabilities

- **5 Turnkey Document Workbenches (No-Login Trial)**:
  - **Document to Markdown**: Instant presets + 3 free guest conversions/day (≤ 2 MiB) + Pro+ High-Accuracy PDF table/two-column & OCR mode (up to **20 / 40 / 60 pages/doc** on Pro / Plus / Team).
  - **Fillable PDF Form Builder**: Visual AcroForm editor (`Text`, `Checkbox`, `Radio`, `Dropdown`) with 3 interactive templates (`onboarding`, `expense`, `nda`).
  - **PDF Table & Invoice to Excel / CSV**: Multi-sheet `.xlsx` / `.csv` extraction with inline cell editing and formula-injection sanitization.
  - **Batch Fillable PDF Mail Merge**: Upload a fillable PDF + CSV to batch-generate flattened/editable PDFs in a single ZIP (full CJK/Unicode font support).
  - **Web & Docs to AI Knowledge Base**: Batch-convert multiple public documentation URLs into a clean Markdown ZIP with `INDEX.md` & YAML frontmatter, SSRF-hardened.
- **Security & Isolation**: DNS-pinned SSRF protection on all URL fetches, isolated worker execution, per-token audience/resource isolation, and standard RFC 9728 / RFC 8414 OAuth 2.1 security controls.

---

## REST API Example

```bash
# Convert a public web URL to clean Markdown
curl -X POST "https://toolkit.fun/api/v1/worker-jobs/anydoc/convert" \
  -H "Authorization: Bearer <YOUR_API_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "url": "https://aiplans.dev/en/guides/mcp-agent-api-cost-guide",
    "quality": "standard"
  }'
```

---

## Plans & Limits

| Plan | Monthly Price (Global / CN) | Conversions / mo | Max File Size | High-Accuracy PDF & OCR | Retention |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Guest** | Free (no login) | 3 / day | 2 MiB | Standard only | 1 hour |
| **Free** | $0 / ¥0 | 10 / mo | 4 MiB | Standard only | 7 days |
| **Pro** | $19 / ¥39 | 300 / mo | 8 MiB | Up to **20 pages/doc** | 30 days |
| **Plus** | $29 / ¥99 | 1,000 / mo | 8 MiB | Up to **40 pages/doc** | 60 days |
| **Team (5 seats)** | $79 / ¥399 | 5,000 / mo | 8 MiB | Up to **60 pages/doc** | 90 days |

---

## License

See [LICENSE](./LICENSE). Public showcase & MCP documentation repository for [Toolkit.fun](https://toolkit.fun).
