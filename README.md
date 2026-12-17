# Contrast

Set up Lakeserve, connect your data sources, and query your Iceberg tables from Claude Code, Codex, Cursor, Gemini CLI or Grok Build. The plugin includes the Contrast MCP connection and a setup skill.

## Get started

Enable Contrast in your client. When prompted, sign in in your browser and select your workspace. Then ask your agent to show which data sources are connected and which tables are ready to query.

Try these prompts once your data is ready.

- Find the orders table and show me revenue by month.
- Check which of my sources are synced and ready to query.

You'll need a Contrast workspace. Your workspace role determines which setup and ingestion actions you can use. Initial sync time depends on your source and data volume.

## What the tools can do

The hosted server at `https://contrastdb.com/api/mcp` exposes 20 verb-first tools for a Lakeserve workspace, such as `get_warehouse_status`, `create_sync`, `list_tables`, and `execute_sql`. Ten of them only read. Contrast provisions the workspace's warehouse and default database automatically, so your agent can go straight to connecting sources. The tools below create, update, pause, or delete something, and each one runs only when you ask for that action.

**Create, update, and delete**

- `connect_source` starts a browser authorization handoff and stores the source credentials you enter in the browser. Credentials never pass through tool arguments. `delete_source` removes a source and its stored credentials. Warehouse data stays.
- `create_sync` starts syncing source tables into the warehouse. `run_sync` syncs now, and `full=true` recopies the tables. `pause_sync` and `resume_sync` pause or resume one sync, or hold and release all replication from a source. `update_sync_table` changes a table's selected columns and previews first. `delete_sync` removes a sync. Tables already in the warehouse stay.
- `cancel_query` cancels a running query job.
- `submit_feedback` sends a product note, such as a bug, a missing capability, or a docs gap, to the Contrast team.

**What these tools do not do**

Apart from `submit_feedback`, no tool sends email or messages. No tool publishes anything, takes payment, or changes user access or permissions. No tool deletes warehouse rows. `execute_sql` runs read-only Spark SQL: it creates a query job and a retained result and does not change warehouse rows. `connect_source` adds stored source credentials and `delete_source` removes them.

**Read-only tools**

These tools read the workspace: `get_warehouse_status`, `list_source_types`, `list_sources`, `plan_sync`, `get_sync`, `search_catalog`, `get_table`, `list_tables`, `execute_sql`, and `get_query_results`.

**Choose the tools you load**

Add `?read_only=true` to the server URL to load only the read tools, or `?toolsets=sql,catalog` to load chosen groups (`core`, `warehouse`, `sources`, `ingestion`, `catalog`, `sql`, `feedback`, plus `freshness`, `pipelines`, `bi`, `engine`, `analytics`, and `traces` on the full Contrast warehouse, which offers 55 tools). Earlier tool names such as `warehouse_status` and `query_run` keep working as aliases.

Your Contrast workspace advertises the tools it offers, and your role limits which of them you can run.

## Try the plugin locally

- **Cursor.** Copy this folder to `~/.cursor/plugins/local/contrast`, reload Cursor, then check Customize for the Contrast skill and MCP server.
- **Claude Code.** Run `/plugin marketplace add contrastdata/contrast-plugins`, then `/plugin install contrast-warehouse@contrast`. To load this folder directly, run `claude --plugin-dir .`, then open `/mcp` to connect `plugin:contrast-warehouse:contrast`.
- **Gemini CLI.** Run `gemini extensions install https://github.com/contrastdata/contrast-plugins`, then start Gemini and follow the sign-in prompt.
- **Codex.** Install Contrast from the Codex plugin directory, or run `codex mcp add contrast --url https://contrastdb.com/api/mcp` then `codex mcp login contrast`.
- **Grok Build.** Install Contrast from the [Grok Build directory](https://grok-build.directory/plugins/contrast), or run `grok plugin install contrastdata/contrast-plugins --trust` and follow the sign-in prompt.
- **Direct MCP setup.** Use the [Contrast MCP guide](https://docs.contrastdb.com/mcp) to connect without a plugin bundle.

## Connection and privacy

The plugin connects to `https://contrastdb.com/api/mcp` using browser OAuth. Tool calls send their inputs to Contrast and return authorized workspace data to your client. Connected tables can contain personal data. Source connection and ingestion actions can change workspace state when you ask for them. Warehouse SQL is read-only. The package includes the connection configuration, a Markdown skill, and the Contrast icon. Installation requires no scripts, local service, or API key.

Contrast stores imported data for the workspace. Removing a source stops future syncs. Previously imported data follows the workspace's retention and deletion settings. Diagnostic checks in the skill can also reach the first-party health endpoint at `https://api.contrastdb.com/health`.

[Documentation](https://docs.contrastdb.com/mcp) · [Privacy](https://contrastdb.com/privacy) · [Terms](https://contrastdb.com/terms) · [Support](https://contrastdb.com/support)

## MCP Registry

Contrast is listed in the official MCP Registry as `io.github.contrastdata/contrast`.

## Release checklist

- `server.json`'s version must be bumped alongside the plugin manifests.

## License

The plugin configuration, skill, and documentation are MIT licensed. The Contrast service is subject to its terms. Brand names and logos are reserved for identifying Contrast.
