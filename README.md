# Projexion plugin marketplace

Claude Code plugin for [Projexion](https://projexion.io), the construction project management platform.

## Install

```
/plugin marketplace add PROJEXION/projexion-mcp
/plugin install projexion@projexion
/mcp
```

`/mcp` opens the browser login. You sign in with your Projexion account, select which of your accounts the connection may act in, and pick a default.

See [`plugins/projexion/README.md`](plugins/projexion/README.md) for the tool list.

## Use the server without the plugin

Any MCP client that speaks Streamable HTTP with OAuth can connect directly:

```
claude mcp add --transport http projexion https://api.projexion.io/api/mcp
```

Or in `.mcp.json`:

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

## Repository layout

```
.claude-plugin/marketplace.json     catalog of the plugins below
plugins/projexion/                  the plugin: manifest, MCP server config, docs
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

support@projexion.io
