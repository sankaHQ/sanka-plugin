---
description: Check the personal Sanka Bot goal for sales follow-up drafts. Use when the user explicitly invokes /sanka:desk-get-call-draft-setup or asks whether calls already produce drafts.
disable-model-invocation: true
---
# Check sales call drafts

Use only the attached Sanka MCP tools in this thread.

Workflow:

1. Call `desk_get_call_draft_setup` without arguments.
2. If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["desk_actions:read"] }`. Tell the user to reconnect Sanka in their AI client (standard OAuth sign-in on Sanka), following its `reconnect_instructions`. After the user reconnects, retry the same Sanka request.
3. Report the workspace name and code, whether automatic drafts are enabled, and the current goal name if enabled. The setting applies to future eligible Sanka Recorder transcripts. The user reviews drafts in Sanka Bot and no email is sent.
4. If the setting is unavailable, explain the error. Do not infer that drafts are off.

Guardrails:
- Do not call `list_mcp_resources`, `list_mcp_resource_templates`, or `tool_search` as a preflight for this command.
- Call the named Sanka MCP tool directly instead of probing attachment state through discovery tools.
- If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["desk_actions:read"] }` and follow its `reconnect_instructions`.
- Do not report a plugin attachment failure unless a direct call to the named Sanka MCP tool returns a tool-not-found or unavailable error from the client.
- If `auth_status` reports that Sanka is not connected, tell the user to reconnect Sanka in their AI client and follow its `reconnect_instructions`.
- Do not fabricate a connect, OAuth, or login URL.
- Sanka uses standard MCP OAuth: the AI client signs the user in on Sanka's own page. Never ask the user to paste a token, password or URL.
- Keep a status request read-only. Do not read transcripts, messages or customer records.
