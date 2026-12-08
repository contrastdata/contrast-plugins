# Contrast

Set up Lakeserve, connect your data sources, and query your Iceberg tables from Cursor or Claude Code. The plugin includes the Contrast MCP connection and a setup skill.

## Get started

Enable Contrast in your client. When prompted, sign in in your browser and select your workspace. Then ask your agent to show which data sources are connected and which tables are ready to query.

Try these prompts once your data is ready.

- Find the orders table and show me revenue by month.
- Check which of my sources are synced and ready to query.

You'll need a Contrast workspace. Your workspace role determines which setup and ingestion actions you can use. Initial sync time depends on your source and data volume.

## What the tools can do

The hosted server at `https://contrastdb.com/api/mcp` exposes 57 tools. Most of them read the signed-in Contrast workspace. The tools below create, update, or delete something, and each one runs only when you ask for that action.

**Create, update, and delete**

- `bi_create`, `bi_update`, and `bi_delete` create, update, or delete BI datasets, charts, and dashboards. `bi_refresh` refreshes a BI object's stored metadata from its data source. A shared dashboard publishes a share link. Chart and dataset tools do not publish a link.
- `catalog_save` and `catalog_correct` save or edit business definitions. They preview the change first, and save it when you accept that preview.
- `ingestion_start` creates an ingestion connection. `ingestion_edit_table` changes a table's selected columns and previews first. `ingestion_pause`, `ingestion_resume`, and `ingestion_sync` pause, resume, or sync a connection. `ingestion_delete` removes a connection. Tables already in the warehouse stay.
- `sources_connect` starts a browser authorization handoff and stores the source credentials you enter in the browser. Credentials never pass through tool arguments. `sources_verify` checks those saved credentials. `sources_pause` and `sources_resume` hold or resume replication from a source. `sources_delete` removes a source and its stored credentials. Warehouse data stays.
- `pipelines_run` and `pipelines_rerun` start a pipeline build. `pipelines_cancel_run` stops a running build. `pipelines_pause` and `pipelines_resume` pause or resume a saved schedule. A build publishes a new version of that pipeline's warehouse table when the build and tests pass. That version stays in the workspace.
- `query_run` runs read-only Spark SQL. It creates a query job and a retained result, and it does not change warehouse rows. `query_cancel` cancels a query job.
- `warehouse_apply` provisions a warehouse database.

**What these tools do not do**

No tool sends email or messages, publishes to the public, takes payment, or changes user access or permissions. A shared BI dashboard publishes a share link. `sources_connect` adds stored source credentials and `sources_delete` removes them. `pipelines_run` publishes a new version of that pipeline's warehouse table inside the workspace when the build and tests pass. It does not publish that table to the public.

**Read-only tools**

These tools read the workspace: `analytics_projects`, `analytics_report`, `bi_data`, `bi_get`, `bi_list`, `bi_schema`, `catalog_describe`, `catalog_lineage`, `catalog_list`, `catalog_search`, `engine_describe`, `engine_query`, `engine_sql`, `freshness_dashboard`, `freshness_fixes`, `freshness_late`, `freshness_table`, `ingestion_inspect_table`, `ingestion_plan`, `ingestion_status`, `pipelines_list`, `pipelines_logs`, `pipelines_run_status`, `pipelines_runs`, `pipelines_status`, `query_results`, `sources_list`, `sources_status`, `sources_types`, `warehouse_dbt`, `warehouse_plan`, and `warehouse_status`. `bi_data` reads warehouse data and may fill a BI query cache. `warehouse_dbt` returns a dbt profile template and does not run dbt. `freshness_fixes` lists fixes already applied in Contrast.

## Try the plugin locally

- **Cursor.** Copy this folder to `~/.cursor/plugins/local/contrast`, reload Cursor, then check Customize for the Contrast skill and MCP server.
- **Claude Code.** Install it with `/plugin install contrast-warehouse --marketplace contrastdata/contrast-plugins`. To load this folder directly, run `claude --plugin-dir .`, then open `/mcp` to connect `plugin:contrast-warehouse:contrast`.
- **Direct MCP setup.** Use the [Contrast MCP guide](https://docs.contrastdb.com/mcp) to connect without a plugin bundle.

## Connection and privacy

The plugin connects to `https://contrastdb.com/api/mcp` using browser OAuth. Tool calls send their inputs to Contrast and return authorized workspace data to your client. Connected tables can contain personal data. Source connections, ingestion, BI, catalog, pipeline, and warehouse setup actions can change workspace state when you ask for them. Warehouse SQL is read-only. The package includes the connection configuration, a Markdown skill, and the Contrast icon. Installation requires no scripts, local service, or API key.

Contrast stores imported data for the workspace. Removing a source stops future syncs. Previously imported data follows the workspace's retention and deletion settings. Diagnostic checks in the skill can also reach the first-party health endpoint at `https://api.contrastdb.com/health`.

[Documentation](https://docs.contrastdb.com/mcp) · [Privacy](https://contrastdb.com/privacy) · [Terms](https://contrastdb.com/terms) · [Support](https://contrastdb.com/support)

## MCP Registry

Contrast is listed in the official MCP Registry as `io.github.contrastdata/contrast`.

## Release checklist

- `server.json`'s version must be bumped alongside the plugin manifests.

## License

The plugin configuration, skill, and documentation are MIT licensed. The Contrast service is subject to its terms. Brand names and logos are reserved for identifying Contrast.
