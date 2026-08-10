# Projexion plugin

Connects Claude to the [Projexion](https://projexion.io) construction project management platform through Projexion's hosted MCP server.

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

## What Claude can do

Read and write across your Projexion data, scoped to the permissions of your own user in the selected account:

| Tool | What it does |
| --- | --- |
| `list_accounts` | Lists the accounts this connection may act in and marks the default. Pass a returned id as `accountId` on any other tool to run it in that account. |
| `get_graphql_schema` | Returns the GraphQL SDL for named types plus the types they reference, so one call gives a whole shape. |
| `validate_graphql` | Checks a query or mutation against the schema without running it. |
| `execute_graphql` | Runs a query or mutation against the Projexion API. Subscriptions are not supported. |
| `semantic_search` | Finds entities and knowledgebase articles by meaning rather than exact name. |
| `search_knowledgebase` | Searches the Projexion product knowledgebase for how a feature works. |
| `list_integrations` | Lists which integrations supply the account's data and which data types each populates. |
| `run_calculation` | Runs a stored calculation graph and returns its numeric result, optionally scoped to projects and a resolution. |
| `get_skill` | Returns step-by-step instructions for a Projexion skill (a reusable procedure for a complex task). |

The server also advertises tools that read and drive a live Projexion browser session. They do nothing useful in a client that has no such session.

## Authentication

OAuth 2.1 with PKCE and dynamic client registration, against `https://api.projexion.io`. Claude discovers the endpoints from `/.well-known/oauth-protected-resource` and `/.well-known/oauth-authorization-server` and runs the flow itself — there is no token to paste and no secret in this repository.

Tokens are scoped to the account set you grant at consent. Every tool call re-authenticates and re-checks permissions server-side against the resolved account.

## Requirements

- A Projexion account. Sign up at [projexion.io](https://projexion.io).
- Claude Code, or any MCP client that supports remote HTTP servers with OAuth.

## Support

support@projexion.io
