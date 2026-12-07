<img src="../../assets/projexion-logo-no-text-purple.svg" alt="" width="56" align="left">

# Projexion plugin for Claude Code

Connects Claude Code to [Projexion](https://www.projexion.io), construction analytics for general contractors, through Projexion's hosted MCP server. Ask about your portfolio, read live dashboards, run calculations, and update your Projexion workspace without leaving your editor.

This plugin is the Claude Code packaging. The server is plain MCP and works the same from Claude on the web, ChatGPT, Cursor, VS Code and any other MCP client, as the [repository README](../../README.md) and [projexion.io/mcp-docs](https://www.projexion.io/mcp-docs/) describe.

## Install

```
/plugin marketplace add PROJEXION/projexion-mcp
/plugin install projexion@projexion
```

Then sign in:

```
/mcp
```

Pick `projexion` and complete the browser login. You sign in with your normal Projexion account, choose which of your accounts the connection may work in, and set one as the default. It works in exactly the accounts you grant there, and every call re-checks your own permissions.

## Tools

The tool list, with what each one does and which ones write, is in the [repository README](../../README.md#tools).

## Requirements

- An active Projexion account. [Book a demo](https://www.projexion.io/demo/) if you don't have one yet.
- Claude Code.

## Support

[contact@projexion.io](mailto:contact@projexion.io)
