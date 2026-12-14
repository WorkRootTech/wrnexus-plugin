# WRNexus for AI assistants

Private review build. The production endpoint is disabled until public launch.

Sign in to WRNexus with MFA. An organization administrator must enable MCP in Organization → AI. Connect the remote server once through the plugin or use the same URL directly. Check the application and redirect address before granting access. Select only the workspaces and organization-wide permissions you intend to share.

From the standalone plugin checkout, register the directory and install it.

```sh
codex plugin marketplace add .
codex plugin add wrnexus@wrnexus-plugins
```

```sh
claude plugin marketplace add ./
claude plugin install wrnexus@wrnexus-plugins
```

Local review clients should use the review endpoint instead of the production URL.

Try “List my workspaces”, then “Show my available organization balances in Acme.” Manage access in Account → Security → Connected AI apps. All outbound requests require a separate approval in WRNexus. Never approve a request you do not recognize.

See [the tool catalog](docs/tools.json) for the available calls.
