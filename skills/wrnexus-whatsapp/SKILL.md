---
name: wrnexus-whatsapp
description: Use when identifying connected WRNexus WhatsApp template senders.
---

Call list_whatsapp_senders with the chosen context_id. Identify the organization in the response. Use list_whatsapp_templates to select the template. For send_whatsapp use a unique request_id, the template variables and either phone for immediate delivery after approval or audience_id with name, schedule (YYYY-MM-DDTHH:mm) and schedule_zone (IANA timezone) for a campaign. This tool requests live delivery. Never convert a scheduled request into an immediate send. Present the approval_url and check get_approval_status. Never approve for the user.

Check get_workspace_permissions before organization-wide reads. If permission is missing, explain which access the user must grant. Never request a token or password in chat.

For processing or needs_review, check the original approval again. Never submit a replacement automatically. Queued means accepted by the product, including previews. Verify delivery in the product.

If an approval response is lost, call recover_approval with the original request_id and a current context_id for the same workspace and connection. Show the review link only for a pending request. If the result is missing or uncertain, check WRNexus history and never resubmit automatically.

Only when the user explicitly asks to withdraw a pending request, call withdraw_approval with its approval_id and a current context_id for the same workspace and connection. Confirm the operation and workspace first. A cancelled result invalidates the review link. For automation steps or already approved or queued work, check the product directly. Never report delivery as stopped based on a withdrawal error.

Use list_whatsapp_audiences to select the active audience by name and ID before calling list_whatsapp_templates with audience_id. Confirm ambiguous matches. Use list_whatsapp_campaigns for the latest 30 campaigns. Submitted includes delivered. Keep simulations separate.
