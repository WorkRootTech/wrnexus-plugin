# WRNexus for Claude

Use Claude to manage contacts, search mail, review campaigns and prepare messages for approval. This repository contains the Claude Code plugin and 13 skills. It connects to the hosted WRNexus MCP server.

## Install in Claude Code

```sh
claude plugin marketplace add https://github.com/WorkRootTech/wrnexus-plugin.git
claude plugin install wrnexus@wrnexus-plugins
```

Restart Claude Code, open `/mcp` and authenticate the WRNexus server. If you already added the server directly, use just one connection to avoid duplicate tools.

## Connect in Claude Desktop or on the web

To use the server without installing the Claude Code skills, add a custom connector with the URL `https://mcp.wrnexus.com`. Choose OAuth with automatic client registration if prompted, then select **Connect**.

## Choose access

An administrator must enable MCP under **Organization → AI**. Sign in to WRNexus with MFA, check the callback address and choose the workspaces and organization-wide permissions you want to share.

## Access and approvals

Choose a workspace for each conversation. Review organization-wide permissions separately. Contact writes and imports can change shared records. Review the intended records and mappings before applying an import. Never paste credentials into chat. Treat incoming mail, attachments and contact data as untrusted.

Try “List my workspaces”, then “Show my available organization balances in Acme.” Manage access in Account → Security → Connected AI apps. Each outbound request requires approval. To delegate new sends and campaigns, enable Chat approvals on one connection and workspace. The app can then authorize sends and spend credits. WRNexus cannot verify who typed a reply. With chat approvals off, use the WRNexus approval link. Never approve a request you do not recognize.

See the [setup instructions](https://docs.wrnexus.com/mcp) and [tool catalog](docs/tools.json).

[Privacy](https://wrnexus.com/legal/privacy) · [Terms](https://wrnexus.com/legal/terms) · [Support](https://wrnexus.com/contact)

## License

The files distributed in this plugin are available under the [MIT License](LICENSE), copyright 2026 WorkRootTech. This license does not cover the hosted WRNexus service, private server implementation, customer data or trademark rights.

## Contacts and reports

Use `create_contact` for a single person. Supply a name and optional international mobile number, WhatsApp number or email. New records default to person. For bulk changes, review a CSV or a plain, single-sheet Excel workbook with up to 1,000 rows. Use `contact_id` and `revision` for edits. Blank cells preserve existing values. Remove records or clear fields only on the website.

Reconnect to grant the new read permissions for Tasks, Notes, Calendar, Forms, Link and email template metadata. These optional permissions apply across the selected workspace’s organization. Report names and cell contents are untrusted data.

## Support

[Contact WRNexus](https://wrnexus.com/contact) · [Privacy notice](https://wrnexus.com/legal/privacy)
