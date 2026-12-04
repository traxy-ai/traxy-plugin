# traxy

Find warm leads and run LinkedIn and email outreach in traxy, and build a client report from that work.

This folder is the Claude plugin. It connects to the traxy MCP server at https://api.traxy.ai/api/v1/mcp. Sign-in is OAuth, using the metadata the server publishes. This folder does not read a value from the machine.

Seven skills are included. `skills/traxy-outbound` runs outreach. `skills/traxy-client-report` builds a client report. `skills/traxy-account` audits the ideal customer and sender limits. `skills/traxy-lead-flow` checks whether today's leads are on pace. `skills/traxy-creators` finds creators to track. `skills/traxy-leads` tidies lead lists. `skills/traxy-workspace` covers the team, billing, and integrations. The version of this package matches the outbound skill (`1.6.26`).

Submit this folder to the Claude plugin directory. The repository root is the package for Cursor, Grok Bot, Codex, and ChatGPT.

## Docs and support

Documentation is at https://docs.traxy.ai. Email support@traxy.ai, or use the contact form at https://traxy.ai/contact.
