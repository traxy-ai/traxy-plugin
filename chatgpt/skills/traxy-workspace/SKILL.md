---
name: traxy-workspace
description: Team and billing for a Traxy workspace. Read who is on the team and the plan, and change them only after the person agrees. Use it when the user asks about teammates, invites, the plan, or invoices.
metadata:
  version: "1.6.26"
---

# Traxy workspace

Skill version 1.6.26. It needs the traxy MCP server connected. Use only the tools your connection lists.

Answer questions about the team and the plan. Change one of them only when the person asked for that change, and only after they agree to the exact change.

## How to look

1. Team. `traxy_get_workspace_team` for who is in the workspace and which invites are pending. Invite, change a role or remove someone only when the person names that person and the role. Those tools are destructive. On a listed-only client, `traxy_find_tools`, then `traxy_call_changing_tool`.
2. Billing. `traxy_get_billing_summary` for the plan, what is included and what renews. A change of plan, a pause or a cancel starts with the matching preview tool. Show the person what it will do. Call the change only after they agree to that preview. If the tool answers `PERSON_ONLY`, give `reviewUrl` and stop.

Do not invent a price or a seat count. If the tool does not return it, say you cannot see it.

## Limits that always hold

- If you write a lead's messages, every message needs the person's approval, and only for a person on an imported list. At most 5 texts per lead. A campaign launches in the traxy app.
- You never resume a sequence a person paused. Do not resume it from this connection. Tell them they resume it on the Campaigns page. If a call answers `PERSON_ONLY`, give its `reviewUrl` and stop. Resuming a paused billing subscription is a billing change, not a sequence. It still needs the person's yes, or the link when the tool is person-only.
- You cannot mark a meeting as booked. Do not say one was booked. Tell the person who agreed to meet and when.

Never show API keys, tokens or authorization headers. Never show tool names, ids or raw errors to the person.
