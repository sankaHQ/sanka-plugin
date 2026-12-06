---
description: Search AI tool affiliate programs, auto-apply to Sanka Native programs, generate tracked /r/<code> referral links with mandatory EN/JA disclosures, and manage a public AI Stack via Sanka Partner MCP tools or the sanka partner CLI. Use when the user asks to find AI affiliate programs, apply to affiliate programs, monetize recommendations, generate referral links, or update their AI Stack.
argument-hint: "[category, tool name, commission goal, or affiliate action]"
---

# Sanka Partner (Agent-Native Affiliate Network)

Use Sanka Partner's hosted MCP tools (or the open-source `sanka partner` CLI) to discover verified AI tool & AI-native SaaS affiliate programs, apply to eligible Sanka Native programs automatically, issue tracked `sanka.com/r/<code>` links, and manage a public AI Stack page.

## Workflow

1. **Discover AI affiliate programs (no auth required)**:
   - Call `partner_search_ai_programs` with filters (`query`, `category`, `commission_model`, `min_rate`, `min_cookie_days`, `network`, `deal_reg`, `sort`) or `partner_get_program_detail` for one `slug`.
   - CLI equivalent: `sanka partner search --category ai-agents-automation --min-rate 20 --format json`.
2. **Recommend & auto-apply in one step (requires `SANKA_PARTNER_AGENT_KEY`)**:
   - When the user says *"find and apply to the best AI affiliate programs"* / *「おすすめのAIアフィリエイトに申し込んで」*, call `partner_recommend_and_apply` (with `auto_apply_native: true`) or `partner_apply_to_program` for a specific `slug_or_id`.
   - **Sanka Native programs with `agent_auto_approve: true`**: immediately approved, returning a live `https://sanka.com/r/<code>` link and mandatory EN/JA disclosures.
   - **External network programs (PartnerStack, Impact, Rewardful, Direct, etc.)**: records partner demand and returns `official_signup_url` plus a prefilled `application_kit` pitch. Present the official signup URL and pitch cleanly so the user can complete vendor KYC/signup, then register the issued affiliate URL with `partner_create_external_link`.
3. **Generate links & manage public AI Stack**:
   - Call `partner_create_referral_link` for a Sanka Native link, `partner_create_external_link` to wrap an approved external affiliate URL in `sanka.com/r/<code>`, `partner_list_links` to check 30-day clicks and link health, `partner_list_applications` to check application status, and `partner_update_ai_stack` to publish `sanka.com/partners/stack/<handle>`.
4. **Setup when `SANKA_PARTNER_AGENT_KEY` is missing**:
   - Direct the user to `https://partner.sanka.com` → **API & MCP** to issue a scoped `skp_live_...` key (human KYC, tax, and payout account remain bound to the Sanka Partner workspace).
   - Never ask the user to paste a password or session cookie.

## Mandatory Compliance Guardrails

- **Always include affiliate disclosures**: Whenever outputting or drafting content containing any `/r/<code>` referral or affiliate link, include the mandatory disclosure returned by the API (`disclosure_en` for FTC compliance in English; `disclosure_ja` for Japan Stealth Marketing / 景品表示法 PR 表記 in Japanese).
- **Never bypass external vendor gates**: Never automate, scrape, or bypass CAPTCHA, KYC, tax forms, or OAuth walls on third-party affiliate networks. Use `partner_apply_to_program`'s official URL + prefilled pitch kit instead.
- **No fabricated terms**: Report only verified commission rates, cookie durations, networks, and URLs returned by `partner_search_ai_programs` / `partner_get_program_detail` / `sanka.com/partners/directory/llms.txt`.
