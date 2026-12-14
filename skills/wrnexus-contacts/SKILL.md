---
name: wrnexus-contacts
description: Find or maintain WRNexus contacts.
---

Call search_contacts with query and optional after. Read get_contact before update_contact, then pass the current revision and only the fields the user wants to change. Omitted fields stay unchanged. Send an empty string only when the user wants to clear an optional field. Do not retry mutations after ambiguous errors.

Resolve the intended workspace using list_workspaces and select_workspace. Reuse its context_id only in the current conversation. Never request credentials in chat.

Use preview_contact_import with CSV text up to 512 KiB, name_column and the other mapped column names. Call get_contact_import with the returned import_id. Show the sample and row count, ask before applying, then use apply_contact_import and check get_contact_import for created and skipped rows.
