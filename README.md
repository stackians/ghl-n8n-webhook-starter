# GoHighLevel (GHL) to n8n Webhook & API v2 Starter Workflow

A production-ready, sanitized **n8n workflow template** (`workflows/ghl-n8n-webhook-sync-template.json`) that connects **GoHighLevel Outbound Webhooks** to **GoHighLevel API v2** (`https://services.leadconnectorhq.com/contacts/upsert`) with real engineering guardrails built in.

Read the full step-by-step architecture guide here:
**[How to Connect GoHighLevel to n8n Using Webhooks and Custom APIs](https://stackians.com/blog/connect-gohighlevel-to-n8n-webhooks-api/)**

## What This Starter Includes

1. **Authenticated Webhook Ingestion (`Header Auth`):** Blocks unauthenticated internet traffic and immediately returns `HTTP 200 OK` via `Respond to Webhook` so GoHighLevel workflows never time out.
2. **Infinite Loop Guard (`n8n-synced` tag check):** Prevents circular GHL <-> n8n trigger loops that burn execution credits and hit API rate limits.
3. **Payload Sanitization & Phone Cleanup:** Strips empty/null custom fields (preventing GHL `422 Unprocessable Entity` errors) and normalizes phone numbers before write-back.
4. **GoHighLevel API v2 Upsert with Retries:** Calls `POST https://services.leadconnectorhq.com/contacts/upsert` with the required `Version: 2021-07-28` header and **Retry on Fail** enabled (3 attempts with backoff) so contacts update cleanly without creating duplicates.

## Quick Setup in n8n

1. Download or copy [`workflows/ghl-n8n-webhook-sync-template.json`](./workflows/ghl-n8n-webhook-sync-template.json).
2. In n8n, open a new workflow and choose **Import from File** (or paste the JSON directly onto the canvas).
3. In GoHighLevel, go to **Sub-Account Settings -> Private Integrations**, create a token with `contacts.readonly` and `contacts.write` scopes, and save it in n8n as an **HTTP Bearer Auth** credential.
4. Create an n8n **Header Auth** credential (for example, Header Name `X-Webhook-Secret`) and attach it to the **Receive GHL Lead Webhook** node.
5. Copy the n8n Production Webhook URL into your GoHighLevel Workflow **Webhook** action and pass `locationId`, `contactId`, `email`, `phone`, `fullName`, `tags`, and `customNeed` in Custom Data.
6. Activate the workflow and send a test lead.

## Need Multi-Account OAuth or Custom AI Lead Scoring?

For multi-sub-account OAuth 2.0 token rotation, AI lead qualification pipelines, or custom CRM portals, explore our [GoHighLevel Custom Development](https://stackians.com/ghl-development/) and [AI Automation Services](https://stackians.com/ai-automations/) at [Stackians](https://stackians.com/).

## License

MIT License.
