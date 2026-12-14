---
name: wrnexus
description: Connect to WRNexus and discover available products.
---

Call get_current_user and list_workspaces. After selection call list_available_products. Operations on organization data require explicit consent, even if a workspace is selected. Send requests must be approved by the person in Account. Use list_automation_approvals to locate individual send requests for workflows and connected bots. Never approve on behalf of the user.

Resolve the intended workspace using list_workspaces and select_workspace. Reuse its context_id only in the current conversation. Never request credentials in chat.

If an approval response is lost, call recover_approval with the original request_id and a current context_id for the same workspace and connection. Show the review link only for a pending request. If the result is missing or uncertain, check WRNexus history and never resubmit automatically.

Only when the user explicitly asks to withdraw a pending request, call withdraw_approval with its approval_id and a current context_id for the same workspace and connection. Confirm the operation and workspace first. A cancelled result invalidates the review link. For automation steps or already approved or queued work, check the product directly. Never report delivery as stopped based on a withdrawal error.
