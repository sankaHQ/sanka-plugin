---
description: Work the workspace's Inquiries, the conversations its own customers start through Sanka's channels (chat widget, hosted link, e-mail, API or in-app), shown in Messages: find and read them with the requester's identity and context, reply or add internal notes, move stages, assign, open a Flow ticket for follow-up, link feature requests and add the knowledge the AI answers from. Use when the user explicitly invokes /sanka:inquiries or asks Sanka about customer inquiries, INQ numbers, replies to customers in the chat widget, or inquiry feature requests.
disable-model-invocation: true
argument-hint: "[what to do with which inquiries, an INQ number, or the reply to send]"
---
# Inquiries

Use only the attached Sanka MCP tools in this thread.

Inquiries are the conversations a workspace's own customers start through Sanka's channels: chat widget, hosted link, e-mail, API or in-app (display ids such as `INQ-42`). In Sanka they appear in Messages next to the workspace's Gmail, Outlook, SMS, LINE and WhatsApp threads; there is no separate Inquiries page. Those provider threads use the workspace message tools (`list_workspace_messages`, `get_workspace_message_thread`, `reply_workspace_message_thread`), and `update_workspace_message_thread` moves them through the same stages and external statuses. They are not Flow Tickets (`list_tickets` and the other ticket tools: internal work tracking), Sanka Bot tickets (`desk_*`: employees' IT requests) or the connected user's own conversations with Sanka support (`support_list_my_tickets`, `support_get_my_ticket`). Requesters see an external status (such as Received, Waiting for you, Resolved), never the stage, internal notes or linked records.

Workflow:

1. Find inquiries with `list_inquiries`: pass `query` for text, a requester e-mail or an INQ number; `assignee` (`me`, `unassigned` or a user id); `account_external_id` or `requester_external_id` for the workspace's own customer identifiers; `priority`, `channel_id`; and `stage_id` or `external_status_id` taken from `list_inquiry_pipelines`. Page with `page` and `limit`.
2. Read one with `get_inquiry` (a UUID or `INQ-42`). It returns the stage, the status the requester sees, the requester's identity and whether it was verified, the account, the context the workspace's app sent, the page it came from, custom fields, linked feature requests and the conversation. Items with `internal: true` are internal notes: never quote them to the requester.
3. To answer the customer, draft the reply and call `reply_inquiry` without `confirm`: it returns a preview with the recipient and a `confirmation_token`, and sends nothing. Show it, and only after the user says yes to exactly that text call again with the same `inquiry_id` and `body`, `confirm: true` and that `confirmation_token`. A public reply goes out by widget and e-mail and cannot be unsent. If the call fails or times out, retry with the same token: it never sends twice and the result says `duplicate: true` when the reply had already gone out. To send the same text again later, preview again for a new token. For a note to the team, call `reply_inquiry` with `visibility: "internal"`; it needs no confirm and never reaches the requester. Pass your own `client_message_id` (a UUID) to make a note's retry safe.
4. To move or assign, call `list_inquiry_pipelines` for stage and external status ids, then `update_inquiry` with `stage_id`, `external_status_id` (what the requester sees until the next stage move; `"stage"` follows the stage again), `assignee` (`me`, a user id or `unassigned`), `priority` (or `none`), `title`, `custom_fields` (by custom field id) or `closed_for_requester`. Only the fields passed change; a new stage also changes what the requester sees, as the pipeline shows.
5. For follow-up work, call `create_ticket_from_inquiry`; it opens a Flow ticket with a summary of the conversation (internal notes only with `include_notes: true`) and links it. Each call opens another ticket: after an error, check the inquiry's tickets with `list_associations` before calling again. Take `pipeline_id` and `stage_key` (a ticket stage's internal value, not its id) from `list_ticket_pipelines`. To link an existing ticket, contact, company, deal or other record instead, use `create_association`, `list_associations` or `delete_association` with object `inquiries`.
6. For product feedback, find the request with `list_feature_requests`, link or unlink it with `link_inquiry_feature_request` (`action: "unlink"` to remove), and rename it or move its status with `update_feature_request`.
7. For the knowledge the Inquiries AI answers customers from, read it with `list_inquiry_knowledge` and add a page (`url`), a site (`site_url`, optionally `path_prefix`) or a document's original bytes as base64 (`file`) with `add_inquiry_knowledge`. Pages are read in the background; check their status with `list_inquiry_knowledge`. These need the Inquiries settings permission.
8. If a tool returns `INQUIRIES_NOT_ENABLED`, tell the user this workspace has not turned Inquiries on and that a workspace admin can enable it. Do not fall back to the Flow ticket, `desk_*` or `support_*` tools.
9. If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["inquiries:read","inquiries:write"] }`. Tell the user to reconnect Sanka in their AI client (standard OAuth sign-in on Sanka), following its `reconnect_instructions`. After the user reconnects, retry the same Sanka request.

Guardrails:
- Do not call `auth_status` or `connect_sanka` as a preflight for this command.
- Do not call `list_mcp_resources`, `list_mcp_resource_templates`, or `tool_search` as a preflight for this command.
- Call the named Sanka MCP tool directly instead of probing attachment state through discovery tools.
- If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["inquiries:read","inquiries:write"] }` and follow its `reconnect_instructions`.
- Do not report a plugin attachment failure unless a direct call to the named Sanka MCP tool returns a tool-not-found or unavailable error from the client.
- If `auth_status` reports that Sanka is not connected, tell the user to reconnect Sanka in their AI client and follow its `reconnect_instructions`.
- Do not fabricate a connect, OAuth, or login URL.
- Sanka uses standard MCP OAuth: the AI client signs the user in on Sanka's own page. Never ask the user to paste a token, password or URL.
- Never send a public reply without showing the preview from `reply_inquiry` and getting the user's yes for exactly that text.
- Never put internal notes, stage names, assignees or linked records in a reply to the requester unless the user asks for that wording.
- AI reply settings and model keys stay in Sanka settings; no tool reads or changes them. Never ask for or send a model key.
- Take stage, status, pipeline and feature request ids from the tools above; do not invent them.
- Do not use local repo files, terminal commands, Django shell, Postgres, or any repo-local fallback for live Sanka data.
- Do not call `search_docs` or `execute` when the inquiry tools cover the request.
