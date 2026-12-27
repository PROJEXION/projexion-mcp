<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/projexion-logo-purple-white.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/projexion-logo-purple-black.svg">
    <img src="assets/projexion-logo-purple-black.svg" alt="Projexion" width="360">
  </picture>
</p>

<p align="center"><strong>Ask your portfolio a question from inside your AI assistant.</strong></p>

<p align="center">
  <a href="https://www.projexion.io/mcp-docs/">MCP docs</a> ·
  <a href="https://claude.ai/directory/projexion">Add to Claude</a> ·
  <a href="https://www.projexion.io">projexion.io</a> ·
  <a href="https://www.projexion.io/demo/">Book a demo</a>
</p>

<p align="center">
  <a href="https://mcptry.com/servers/io.projexion/projexion"><img src="https://mcptry.com/badge/io.projexion/projexion" alt="mcptry"></a>
  <a href="https://glama.ai/mcp/connectors/io.projexion/projexion"><img src="https://glama.ai/mcp/connectors/io.projexion/projexion/badges/score.svg" alt="Projexion MCP connector – tool definition quality and endpoint health on Glama"></a>
  <a href="https://mcp.so/servers/projexion"><img src="https://img.shields.io/badge/mcp.so-listed-6C4CF1" alt="Projexion on mcp.so"></a>
    <a href="https://mcprush.com/to/projexion-mcp?ref=badge"><img src="https://mcprush.com/badge/projexion-mcp/score.svg" alt="Projexion on mcprush"></a>

++</p>

---

Projexion is construction analytics for general contractors: dashboards, KPIs and portfolio risk from Procore, Sage, CMiC, P6 and the rest of your stack. This repository holds the public face of its hosted [Model Context Protocol](https://modelcontextprotocol.io) server: the Claude Code plugin, the MCP Registry entry, and the docs.

Connect Claude, ChatGPT, Cursor, or whatever AI assistant your team already uses, and it can read your dashboards, run your calculations, and update your Projexion workspace. You sign in with your normal Projexion account, and the assistant sees exactly what you see.

> "Which projects slipped this month, and what changed in the schedule?"
>
> "Pull cost-to-complete for the Riverside job and compare it to last quarter."
>
> "Read the margin table off our portfolio overview and tell me what moved."

The full guide, with screenshots and the questions people ask before they connect, is at **[projexion.io/mcp-docs](https://www.projexion.io/mcp-docs/)**.

## Connect

One endpoint works in every MCP client:

```
https://api.projexion.io/api/mcp
```

The first call opens a normal Projexion browser login. Sign in as yourself, choose which of your Projexion accounts the connection may work in, and set one as the default. There's no API key to copy around.

**Claude (web and desktop).** Open [claude.ai/directory/projexion](https://claude.ai/directory/projexion) and add it, or go to Settings → Connectors → Add custom connector and paste the URL above.

**Claude Code, as a plugin.**

```
/plugin marketplace add PROJEXION/projexion-mcp
/plugin install projexion@projexion
/mcp
```

**Claude Code, as a plain server.**

```
claude mcp add --transport http projexion https://api.projexion.io/api/mcp
```

**Any other MCP client** (ChatGPT, Gemini, Cursor, VS Code, Windsurf, Zed, ...):

```json
{
  "mcpServers": {
    "projexion": {
      "type": "http",
      "url": "https://api.projexion.io/api/mcp"
    }
  }
}
```

Some clients spell the transport `streamable-http`, and a few expect a different top-level key. Their own MCP docs show where the file lives.

The server is also listed in the official [MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers?search=io.projexion/projexion) as `io.projexion/projexion`; [`server.json`](server.json) is that entry and the source of truth for it. A push to `master` that changes `server.json` publishes it through [`publish-registry.yml`](.github/workflows/publish-registry.yml); bump `version` with every change, since the registry refuses a version it already holds.

## Tools

Your assistant shows these names when it asks permission. Every tool carries MCP annotations (title plus read-only / destructive / idempotent hints), so clients can tell which calls to confirm first. Anything marked **writes** can change something in your Projexion workspace. Nothing writes back to Procore, your ERP, or any other source system: Projexion only reads from those.

| Tool | What it does | Access |
| --- | --- | --- |
| `list_accounts` | Lists the Projexion accounts this connection can work in, and which one is the default. Pass a returned id as `accountId` on any other tool. | read-only |
| `semantic_search` | Finds projects, dashboards, calculations, and help articles by what you mean rather than the exact name. | read-only |
| `search_knowledgebase` | Searches Projexion's help articles for how a feature works. | read-only |
| `list_integrations` | Lists which connected systems supply your data, and what each one brings in. | read-only |
| `get_graphql_schema` | Looks up how Projexion's data is laid out, for named types and everything they reference. | read-only |
| `validate_graphql` | Checks a query or mutation against the schema without running it. | read-only |
| `read_graphql` | Reads data from your Projexion workspace with a GraphQL query. Refuses mutations. | read-only |
| `write_graphql` | Changes data in your Projexion workspace with a GraphQL mutation, like adding a note or updating a dashboard. Needs write access. | **writes** |
| `find_calculations` | Finds saved calculations by name, many at once. | read-only |
| `run_calculation` | Runs one saved calculation and returns the number, for every project or just the ones you pick. | writes |
| `run_calculations` | Runs a batch of saved calculations in one call, optionally split per project. | writes |
| `get_table_content` | Reads the rows of a table or scorecard on a dashboard from the numbers already calculated, so nothing has to run again. | read-only |
| `get_widget_content` | Reads what a dashboard widget shows: a single number, table rows, chart lines. | read-only |
| `show_widget` | Draws a Projexion chart in the conversation, the way the web app draws it. | read-only |
| `get_skill` | Gets step-by-step instructions for a bigger task, like building a dashboard or an Argus monitor. | read-only |
| `get_account_skill` | Lists your company's own report setups, like the job cost report, and loads the one you asked for. | read-only |
| `read_account_skill_attachment` | Reads a reference file attached to one of those report setups. | read-only |
| `run_account_skill` | Runs one of your company's published reports for a project or the portfolio and hands back the finished document. It can also do a test run of a draft. | writes |
| `save_account_skill` | Edits the name, description, or instructions of one of your company's report setups. Needs the Account skills permission. | **writes** |
| `save_account_skill_attachment` | Adds a reference file to a report setup. Needs the Account skills permission. | **writes** |
| `read_report_template` | Reads a report's layout, section by section, and where each figure on it comes from. | read-only |
| `edit_report_template` | Changes the layout of a web-page report: headings, text, tables, or the order things come in. Changes stay in a draft until someone publishes them. | **writes** |
| `edit_report_workbook` | Changes cells and rows in an Excel report's draft. | **writes** |
| `save_report_template_setup` | Sets which calculations, dashboard tables, and project fields feed a report's draft, and what the AI should write in it. | **writes** |
| `publish_report_template` | Makes a report's draft the version everyone gets from the next run on. | **writes** |
| `save_document` | Saves a finished document (a filled report, an export) and returns a download link. | writes |
| `show_document` | Shows a saved HTML document in the conversation, with print and open-in-tab buttons. | read-only |
| `suggest_follow_ups` | Offers up to three concrete next steps at the end of a task. | read-only |

`widget_view_graphql` is also listed. It is internal to the chart view that `show_widget` draws, which uses it to load its own data, and is not meant to be called from a conversation.

**Long calculations.** A calculation across the whole portfolio can take a while. If it isn't done in 30 seconds, `run_calculation` returns a `pollId`, and the assistant checks back with it instead of holding the request open. Each answer comes back in one piece, with no progress stream, which keeps it working the same way in every client.

## Access and security

- OAuth 2.1 with PKCE and dynamic client registration. The client discovers the endpoints from `/.well-known/oauth-protected-resource` and runs the flow itself, so there's no token to paste and no secret in this repository.
- Listing the tools needs no login, so directories and clients can see what the server offers. Calling any tool does.
- The connection works only in the accounts you grant at the consent screen.
- At the consent screen you also choose read-only or read and write access (`projexion.read`, `projexion.write`). A read-only connection does not see the tools that write and cannot call them.
- Every call re-checks your own permissions for the account it works in. If you can't see a project, dashboard, or cost figure in Projexion, neither can the assistant, whichever AI is behind it.
- An active Projexion account is the only requirement: no paid add-on and no admin role. MCP access is included in every plan.

Projexion is SOC 2 Type II compliant. See the [Trust Center](https://trust.projexion.io), the [privacy policy](https://www.projexion.io/privacy/) and the [terms](https://www.projexion.io/terms/).

## Repository layout

```
server.json                         the MCP Registry entry for io.projexion/projexion
.github/workflows/                  publishes server.json to the MCP Registry
.claude-plugin/marketplace.json     Claude Code marketplace: catalog of the plugins below
plugins/projexion/                  the Claude Code plugin: manifest, MCP server config, docs
assets/                             brand marks
```

Validate plugin changes before pushing:

```
claude plugin validate .
claude plugin validate ./plugins/projexion
```

Users pick up plugin changes with `/plugin marketplace update projexion`.

## License

The files in this repository are released under the [MIT License](LICENSE). The Projexion name and logos in `assets/` are trademarks of Projexion, Inc and are not covered by it; see [TRADEMARKS.md](TRADEMARKS.md). Use of the Projexion service itself is governed by your agreement with Projexion and the [terms](https://www.projexion.io/terms/).

## Support

Email [contact@projexion.io](mailto:contact@projexion.io) or ask your Projexion contact directly.
