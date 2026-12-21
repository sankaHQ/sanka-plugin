---
description: Set up or pause personal sales follow-up drafts in Sanka Bot. Use when the user explicitly invokes /sanka:desk-set-call-draft-setup or wants a goal to draft emails automatically after sales call transcription.
disable-model-invocation: true
argument-hint: "[workspace and goal name or existing goal ID, enable or pause]"
---
# Set up sales call drafts

Use only the attached Sanka MCP tools in this thread.

Workflow:

1. Call `desk_get_call_draft_setup`. Match the workspace name or code to the request. If the workspace is wrong or unclear, stop and ask. Keep its `workspace_id` for the write.
2. If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["desk_actions:read","desk_actions:write"] }`. Tell the user to reconnect Sanka in their AI client (standard OAuth sign-in on Sanka), following its `reconnect_instructions`. After the user reconnects, retry the same Sanka request.
3. If drafts are already on, report the current goal and leave it in place. Pause only when the user explicitly requests it for that exact destination. If drafts are already off and the user wants to pause, stop here.
4. Require an explicit request for the change and goal. For a new goal, explain that setup creates and locks a private goal for draft review if the user has not already requested this. Ask for any missing choice. Use `desk_set_call_draft_setup` with the saved `workspace_id`, `confirmed: true` and one destination.
   - Enable with `enabled: true` and `goal_name` to create or reuse a matching personal goal. To select an existing editable locked Sanka goal by ID, use `goal_id` alone with `enabled: true`.
   - Pause with `enabled: false` and the active `goal_id` from step 1.
5. Read `desk_get_call_draft_setup` again, including after a timeout. Check the same workspace, requested state, goal ID if enabled and `sends_email: false`. Report any mismatch without retrying. Tell the user to record with consent, confirm one customer and one deal when saving, and review the result in Sanka Bot after transcription.

Guardrails:
- Do not call `list_mcp_resources`, `list_mcp_resource_templates`, or `tool_search` as a preflight for this command.
- Call the named Sanka MCP tool directly instead of probing attachment state through discovery tools.
- If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["desk_actions:read","desk_actions:write"] }` and follow its `reconnect_instructions`.
- Do not report a plugin attachment failure unless a direct call to the named Sanka MCP tool returns a tool-not-found or unavailable error from the client.
- If `auth_status` reports that Sanka is not connected, tell the user to reconnect Sanka in their AI client and follow its `reconnect_instructions`.
- Do not fabricate a connect, OAuth, or login URL.
- Sanka uses standard MCP OAuth: the AI client signs the user in on Sanka's own page. Never ask the user to paste a token, password or URL.
- Never switch another destination, lock an existing draft goal, change permissions, create a numeric CRM goal, start recording, read transcripts or send mail.
- Leave Google Calendar connections and historical recordings untouched. No browser workaround if a tool is missing.
