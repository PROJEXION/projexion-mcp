<img src="../../assets/projexion-logo-no-text-purple.svg" alt="" width="56" align="left">

# Projexion plugin

Connects Claude Code to [Projexion](https://projexion.io) — risk intelligence for general contractors — through Projexion's hosted MCP server. Ask about your portfolio, read live dashboards, run calculations, and make changes, without leaving your editor.

This plugin is the Claude Code packaging. The server itself is plain MCP and works the same from any client — Claude, ChatGPT, Gemini, Cursor, VS Code, Windsurf, Zed — as described in the [repository README](../../README.md).

## Install

```
/plugin marketplace add PROJEXION/projexion-mcp
/plugin install projexion@projexion
```

Then authenticate:

```
/mcp
```

Pick `projexion` and complete the browser login. You log in with your normal Projexion account, choose which of your accounts the connection may act in, and designate one as the default. The connection can act in exactly the accounts you grant at that screen — no others.

## What the assistant can do

Read and write across your Projexion data, scoped to the permissions of your own user in the selected account:

| Tool | What it does | |
| --- | --- | --- |
| `list_accounts` | Lists the accounts this connection may act in and marks the default. Pass a returned id as `accountId` on any other tool to run it in that account. | read-only |
| `get_graphql_schema` | Returns the GraphQL SDL for named types plus the types they reference, so one call gives a whole shape. | read-only |
| `validate_graphql` | Checks a query or mutation against the schema without running it. | read-only |
| `execute_graphql` | Runs a query or mutation against the Projexion API. Subscriptions are not supported. | **writes** |
| `semantic_search` | Finds entities and knowledgebase articles by meaning rather than exact name. | read-only |
| `search_knowledgebase` | Searches the Projexion product knowledgebase for how a feature works. | read-only |
| `list_integrations` | Lists which integrations supply the account's data and which data types each populates. | read-only |
| `run_calculation` | Runs a stored calculation graph and returns its numeric result, optionally scoped to projects and a resolution. Waits up to 30 seconds, then hands back a `pollId` to call it again with. | writes |
| `get_table_content` | Reads a table or scorecard widget's calculated rows, with their column headers, straight from the render cache — no calculation is triggered. Pages with `offset` / `limit`. | read-only |
| `get_widget_content` | Reads a widget's rendered content: single numbers, table rows, chart series, and so on. | read-only |
| `get_skill` | Returns step-by-step instructions for a Projexion skill (a reusable procedure for a complex task). | read-only |

Every tool carries MCP annotations — a title plus the read-only / destructive / idempotent hints — so your client can tell which calls need confirming before it makes one. `execute_graphql` is the only one marked destructive: the schema's mutations reach every entity your permissions allow. `run_calculation` writes without destroying (it fills the calculation cache), and the rest change nothing.

Pass `widgetIds` to the two content readers to name the widgets you want, from any dashboard you can access. Omitting `widgetIds` falls back to whatever is on your screen in the Projexion web app, which returns nothing over this connection.

One more tool exists but is not offered here: `navigate_to` drives the browser the user is looking at, and there is none behind an MCP connection, so the server does not advertise it and will not run it.

### Long calculations

A portfolio-wide graph can outrun a single tool call. `run_calculation` waits up to 30 seconds for a result and otherwise returns a `pollId`, which is a second call away from the answer — so the assistant reports progress in the conversation rather than holding a request open.

There is no live progress stream. This server answers each request and closes, and offers no server→client event stream, which is what keeps it working identically in every MCP client rather than only in those that implement progress notifications.

## Authentication

OAuth 2.1 with PKCE and dynamic client registration, against `https://api.projexion.io`. The client discovers the endpoints from `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server` and runs the flow itself — there is no token to paste and no secret in this repository.

Tokens are scoped to the account set you grant at consent. Every tool call re-authenticates and re-checks permissions server-side against the resolved account.

## Requirements

- A Projexion account. Sign up at [projexion.io](https://projexion.io).
- Claude Code, or any MCP client that supports remote HTTP servers with OAuth.

## Support

support@projexion.io
