<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/projexion-logo-purple-white.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/projexion-logo-purple-black.svg">
    <img src="assets/projexion-logo-purple-black.svg" alt="Projexion" width="360">
  </picture>
</p>

<p align="center"><strong>Risk intelligence for general contractors — now inside your AI assistant.</strong></p>

<p align="center">
  <a href="https://projexion.io">projexion.io</a> ·
  <a href="https://app.projexion.io">Sign in</a> ·
  <a href="https://calendly.com/joe-1155/projexion">Book a demo</a>
</p>

---

## What is Projexion?

Construction data lives in fourteen different systems. Procore holds the RFIs, Sage holds the cost, P6 holds the schedule, and the number your VP actually asked for lives in a spreadsheet somebody rebuilt last Thursday. Getting a straight answer about a project means chasing exports.

Projexion sits on top of the stack you already run and turns it into one intelligence layer. It connects to Procore, Sage 300 CRE, Autodesk, P6 and Excel, keeps itself in sync nightly, and hands your team finished output — live dashboards, portfolio-wide calculations, and Argus, the morning briefing that watches every project's metrics overnight and tells each person the five to ten things worth acting on today.

No migrations. No retraining. Your team keeps working the same way.

## What this repository is

Projexion's hosted [Model Context Protocol](https://modelcontextprotocol.io) server, packaged as a Claude Code plugin. MCP is an open standard, so the server is not tied to one model or one vendor: connect it to Claude, to ChatGPT, to Gemini, or to whatever your team runs in Cursor, VS Code, Windsurf or Zed. The assistant then reads your portfolio, runs the calculations, and makes the changes for you — in the place you already work.

> "Which projects slipped this month, and what changed in the schedule?"
>
> "Pull the cost-to-complete for the Riverside job and compare it to last quarter."
>
> "Build me a dashboard tracking open RFIs by subcontractor."

## Install

### Claude Code

The plugin in this repository is the one-command path:

```
/plugin marketplace add PROJEXION/projexion-mcp
/plugin install projexion@projexion
/mcp
```

`/mcp` opens the browser login. You sign in with your Projexion account, select which of your accounts the connection may act in, and pick a default. It can act in exactly the accounts you grant there — no others.

See [`plugins/projexion/README.md`](plugins/projexion/README.md) for the full tool list.

### Any other MCP client

Plugins are a Claude Code feature; the server behind them is plain MCP. Point any client that speaks Streamable HTTP with OAuth at the same endpoint and you get the identical tools:

```
https://api.projexion.io/api/mcp
```

Most clients take that URL in a JSON config:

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

Some spell the transport `streamable-http` rather than `http`, and a few still expect the server entry under a different top-level key — check your client's own MCP documentation for where the file lives. Claude Code also has a one-liner:

```
claude mcp add --transport http projexion https://api.projexion.io/api/mcp
```

Whichever client you use, the first call triggers the same browser login. No API key to issue, paste or rotate.

## Security

OAuth 2.1 with PKCE and dynamic client registration — no token to paste, and no secret in this repository. Every tool call re-authenticates and re-checks your own user's permissions server-side against the account it resolves to, so no assistant, whichever model is behind it, can reach further than you can. Projexion is SOC 2 Type II compliant; see [trust.projexion.io](https://trust.projexion.io).

## Repository layout

```
.claude-plugin/marketplace.json     catalog of the plugins below
plugins/projexion/                  the plugin: manifest, MCP server config, docs
assets/                             brand marks
```

Validate changes before pushing:

```
claude plugin validate .
claude plugin validate ./plugins/projexion
```

Users pick up changes with `/plugin marketplace update projexion`.

## Privacy

The server reads and writes your Projexion data on your behalf, scoped to the accounts you grant at consent and to your user's permissions in each. See the [Projexion privacy policy](https://projexion.io/privacy).

## Support

[support@projexion.io](mailto:support@projexion.io) · [contact@projexion.io](mailto:contact@projexion.io)
