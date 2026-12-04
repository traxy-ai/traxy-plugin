# traxy

Research people and companies, work from imported lists, and draft campaigns you review in traxy. Every message needs your approval, and campaigns launch in the traxy app.

This folder is the Claude plugin, version 0.2.0. It connects to the traxy MCP server at https://api.traxy.ai/api/v1/mcp/claude. Sign-in is OAuth, using the metadata the server publishes. This folder does not read a value from the machine. It has no request headers.

Four skills are included. `skills/traxy-account` reads the ideal customer. `skills/traxy-leads` keeps imported lists tidy. `skills/traxy-workspace` covers the team and billing. `skills/traxy-client-report` builds a client report. This package uses the same skills as the chatgpt/ folder, at the same version.

Submit this folder to the Claude plugin directory. The repository root is the package for Cursor, Grok Bot, and Codex, and it uses a different server. The chatgpt/ folder is the ChatGPT package.

## Docs and support

Documentation is at https://docs.traxy.ai. Email support@traxy.ai, or use the contact form at https://traxy.ai/contact.
