---
description: Update expense in live Sanka. Use when the user explicitly invokes /sanka:update-expense.
disable-model-invocation: true
argument-hint: "<id and changes>"
---
# Update Expense

Use only the attached Sanka MCP tools in this thread.

Workflow:

1. Require the target record identifier and the changes to apply. If either is missing, ask a concise follow-up.
2. Attachments are optional when the user did not provide or require one. If the change includes a receipt image (PNG, JPEG, WebP, HEIC, GIF), invoice, PDF, screenshot, or local attachment path, upload the original file first and keep the returned `file_id`. Note that passing `attachment_file_ids` on `update_expense` replaces the expense's existing attachments.
   - In local Sanka plugin clients, when the user provides a local receipt or invoice path, call `upload_expense_attachment` with `local_file_path` set to that exact absolute path.
   - In hosts that attach files directly as MCP file parameters (such as ChatGPT), call `upload_expense_attachment` with `receipt_file`.
   - For a small, already available `content_base64` payload, call `upload_expense_attachment`.
   - For an oversized client-local PDF/path or a payload that may truncate as one tool argument, call `start_expense_attachment_upload` with the same `local_file_path`, append every chunk with `append_expense_attachment_upload_chunk` using `local_file_path`, the returned `next_offset`, and `local_chunk_size` at or below the returned `chunk_size`, then call `finish_expense_attachment_upload`.
   - Multiple append calls are expected. Do not abandon a user-provided or required attachment or update the expense without its `file_id` only because the upload needs many chunks.
3. Call `update_expense` with the changes and any uploaded attachment ids in `attachment_file_ids`. Preserve the source `amount` and `currency`. If the user, receipt, payment record, or another authoritative source supplies the workspace-base amount, pass that exact value as `base_currency`; otherwise omit it and let Sanka calculate the conversion.
4. If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["expenses:write"] }`. Tell the user to reconnect Sanka in their AI client (standard OAuth sign-in on Sanka), following its `reconnect_instructions`. After the user reconnects, retry the same Sanka request.
5. Read the updated expense back with `get_expense` when attachment confirmation, base currency, or final status matters. Summarize the updated expense and the changed fields clearly.

Guardrails:
- Do not call `auth_status` or `connect_sanka` as a preflight for this command.
- Do not call `list_mcp_resources`, `list_mcp_resource_templates`, or `tool_search` as a preflight for this command.
- Call the named Sanka MCP tool directly instead of probing attachment state through discovery tools.
- Do not report a plugin attachment failure unless a direct call to the named Sanka MCP tool returns a tool-not-found or unavailable error from the client.
- If the direct tool call returns `Auth required`, `missing_scope`, or `insufficient_scope`, call `auth_status` exactly once with `{ required_scopes: ["expenses:write"] }` and follow its `reconnect_instructions`.
- If `auth_status` reports that Sanka is not connected, tell the user to reconnect Sanka in their AI client and follow its `reconnect_instructions`.
- Do not fabricate a connect, OAuth, or login URL.
- Sanka uses standard MCP OAuth: the AI client signs the user in on Sanka's own page. Never ask the user to paste a token, password or URL.
- Do not use local repo files, terminal commands, Django shell, Postgres, or any repo-local fallback for live Sanka data.
- Do not call `search_docs` or `execute` when `update_expense` covers the request.
- Do not guess target ids or mutate records when the requested change is ambiguous.
- Do not infer `base_currency` from an ad hoc exchange rate or hide the actual payment amount only in the description. An explicit `base_currency` overrides Sanka's automatic conversion, so use it only for an authoritative documented base amount and read the expense back when the exact value matters.
- If the client only exposes a user-provided local attachment path, pass only that exact path as `local_file_path` to the expense attachment upload tools. Do not manually print, summarize, or shuttle base64 through the chat.
- Preserve the original receipt or invoice bytes. Do not compress, rasterize, summarize, or replace a PDF with extracted text unless the original upload actually fails and the user explicitly approves a substitute.
- Do not skip an attachment that the user provided or required unless the upload failed and the user explicitly approves updating the expense without it.
