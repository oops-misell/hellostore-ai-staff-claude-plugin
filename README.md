# Hellostore AI Staff for Claude

Hellostore AI Staff is a Shopify app that answers shoppers in your online store. This plugin lets the store owner ask Claude how that service is doing and adjust it.

## What you can ask

- "How is my store doing?" / 「店の調子は？」
- "Are there inquiries waiting for a reply?" / 「問い合わせはある？」
- "What should I fix in my AI Staff settings?" / 「設定で足りないところは？」

## What it includes

- The Hellostore AI Staff connector (`https://ai.hellostoreai.com/mcp`).
- One skill, `store-briefing`, with instructions for short store reports and settings reviews. It contains no scripts or hooks.

## Requirements

- A Shopify store with Hellostore AI Staff, on any plan. Reading inquiries needs the Standard or Pro plan, and morning report numbers appear only where the plan includes the report.
- Sign-in by approving the connection in your Shopify admin. Each connection reaches one store, expires after at most 30 days, and can be revoked in the app.
- Use it from claude.ai. Signing in from Claude Code is not supported yet.
- Optional: a Shopify connector, if you also want sales, orders and sessions in the report. Without it, the report covers AI Staff only.

## What data is sent

Claude calls the connector to read your service settings, saved store knowledge, saved morning report numbers, knowledge-gap counts and open inquiry counts. Where enabled, it can read one inquiry, with email addresses, phone numbers and URLs hidden. A settings change is sent only as a proposal first and is applied after you approve the preview. If you use a Shopify connector, Claude reads sales and visit totals through that connector; this plugin does not send them to Hellostore AI Staff.

- Privacy policy: https://ai.hellostoreai.com/privacy?lang=en
- Help: https://help.hellostoreai.com/ai-staff/en/guide/ai-tools/
