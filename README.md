# traxy

Skills and the MCP connector for traxy. One package works with Claude Code, Cursor, Grok Bot, Codex, and ChatGPT.

The MCP server is `https://api.traxy.ai/api/v1/mcp`. Sign-in is OAuth, using the metadata the server publishes. This package has no API key, no client secret, and no request headers.

Two skills are included:

- `skills/traxy-outbound` runs outreach: audience, campaign draft, messages, replies, and results.
- `skills/traxy-client-report` builds a client report from traxy data.

The version of this package matches the outbound skill (`1.6.24`).

## Claude Code

The marketplace file is `.claude-plugin/marketplace.json` and the plugin file is `.claude-plugin/plugin.json`. In Claude Code:

```text
/plugin marketplace add traxy-ai/traxy-plugin
```

The same addition from the shell, as documented for Claude Code:

```bash
claude plugin marketplace add traxy-ai/traxy-plugin
```

Install the plugin id `traxy@traxy`. The skills load from `skills/`. The MCP server loads from `.mcp.json` (`type` `http`, the server URL above). Claude Code also accepts `streamable-http` as an alias of `http`.

## Cursor and Grok Bot

Both clients document the same plugin file, `.cursor-plugin/plugin.json`, plus `skills/` and an MCP server entry. This package sets `skills` to `./skills/` and `mcpServers.traxy.url` to the server above, with no headers. The logo is `assets/logo.png`.

Listing on the marketplace is a submission of this public repository:

- Cursor: https://cursor.com/marketplace/publish
- Grok, Grok Bot, and Cursor: https://grok.com/marketplace/submit-a-plugin

A root `plugin.json` is also included, in the Agent Plugins format those clients load.

## Codex

The portable package is the root `plugin.json` (Agent Plugins schema, with OpenAI presentation under `extensions.com.openai`) and `mcp.json`. Skills are in `skills/`. There is no `.codex-plugin/plugin.json`: OpenAI's packaging docs say an `extensions.com.openai` object replaces that file rather than merging with it.

To connect the MCP server without a plugin install, add this to `~/.codex/config.toml` (or a project `.codex/config.toml` in a trusted project). These are the documented remote-server fields. OAuth is the client's default. Do not add a bearer token or a client secret.

```toml
[mcp_servers.traxy]
url = "https://api.traxy.ai/api/v1/mcp"
```

`codex plugin marketplace add` loads a marketplace described by `.agents/plugins/marketplace.json`. This repository does not include that file. The documented local path is relative to the `.agents/plugins` directory and must stay inside it, so it cannot point at this repository's root. Use the config block above, or install this directory as a portable plugin where your client accepts a `plugin.json` folder.

## ChatGPT

Add a custom MCP server and use this URL, including the path:

```text
https://api.traxy.ai/api/v1/mcp
```

ChatGPT's docs for that form are [Connect and test your plugin](https://developers.openai.com/plugins/deploy/connect-chatgpt) and [Add a custom MCP server](https://developers.openai.com/api/docs/guides/custom-mcp-server). There is no separate ChatGPT manifest beyond the portable plugin (`plugin.json`, `mcp.json`, and `skills/`). A custom connector loads the MCP server. The skills are part of the plugin package, not part of the URL alone.

Publishing into the plugin directory shared by ChatGPT and Codex is a submission of this package in OpenAI's plugin flow. This repository does not submit itself.

## Sign-in

The server is OAuth only. Clients discover the authorization server from the MCP metadata and register with dynamic client registration. Nothing in this repository is a credential.

traxy accepts these callbacks without an extra allowlist entry:

- Claude on the web: `https://claude.ai/api/mcp/auth_callback` and `https://claude.com/api/mcp/auth_callback`
- ChatGPT, when it uses the stable redirect: `https://chatgpt.com/connector_platform_oauth_redirect`
- Cursor: `cursor://anysphere.cursor-mcp/oauth/callback` and `https://www.cursor.com/agents/mcp/oauth/callback`
- A loopback redirect on `localhost` or `127.0.0.1` with an explicit port (Claude Code, Codex, and the Cursor desktop app use this shape)

If sign-in stops with a redirect error, the client used a callback traxy has not allowed yet. ChatGPT can use a per-connection callback (`https://chatgpt.com/connector/oauth/...`) when the authorization server does not advertise issuer identification. Grok Bot's callback is not in the built-in list. Those two need a change on traxy's side before sign-in can succeed.
