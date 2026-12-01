---
description: Ask the workspace's admins to let the user use one of the workspace's integration accounts, such as the company HubSpot or Salesforce, with the reason the user gives. Free. Use when the user explicitly invokes /sanka:request-integration-access.
disable-model-invocation: true
argument-hint: "<account_ref from a Sanka result, and why you need it>"
---
# Request Integration Access

Use only the attached Sanka MCP tools in this thread.

Workflow:

1. Require the account's `account_ref` exactly as a Sanka tool already returned it in this conversation: from `requestable` on the refusal (`READ_ACTION_CONNECT_REQUIRED`, `ACCESS_REQUIRED`, `ACCOUNT_CHOICE_REQUIRED` or `ACCOUNT_NOT_ALLOWED`), which also lists the accounts that need an approver. When several are listed, ask the user which one. When the conversation holds none, ask the user to repeat their question so Sanka can return the accounts; do not run a read Action just to find refs (each run costs Sanka Credits), and never invent a ref.
2. Require the reason in the user's own words. If they gave none, ask for it; never write one for them.
3. Call `request_integration_access` with `account_ref` and `reason`. It is free and runs nothing.
4. If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["mcp:access"] }`. Tell the user to reconnect Sanka in their AI client (standard OAuth sign-in on Sanka), following its `reconnect_instructions`. After the user reconnects, retry the same Sanka request.
5. Tell the user the request is pending until a workspace admin decides; the admins are told in Sanka and by e-mail, and the user is told in Sanka when one decides. Asking again while it is pending returns the same request.
6. Mention the other way forward: connecting their own login under Personal integrations in their Sanka account settings.
7. On `INTEGRATION_ACCOUNT_NOT_FOUND`, the ref is not one of this workspace's accounts: take one from a Sanka result again.

Guardrails:
- Do not call `auth_status` or `connect_sanka` as a preflight for this command.
- Do not call `list_mcp_resources`, `list_mcp_resource_templates`, or `tool_search` as a preflight for this command.
- Call the named Sanka MCP tool directly instead of probing attachment state through discovery tools.
- If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["mcp:access"] }` and follow its `reconnect_instructions`.
- Do not report a plugin attachment failure unless a direct call to the named Sanka MCP tool returns a tool-not-found or unavailable error from the client.
- If `auth_status` reports that Sanka is not connected, tell the user to reconnect Sanka in their AI client and follow its `reconnect_instructions`.
- Do not fabricate a connect, OAuth, or login URL.
- Sanka uses standard MCP OAuth: the AI client signs the user in on Sanka's own page. Never ask the user to paste a token, password or URL.
- Do not use local repo files, terminal commands, Django shell, Postgres, or any repo-local fallback for live Sanka data.
- Do not call `search_docs` or `execute` when `request_integration_access` covers the request.
- Ask for access only when the user asks for it, with their own reason. Never request access on your own initiative.
- Requesting access grants nothing: never tell the user they have access until an admin approves.
