# Contrast

Set up Lakeserve, connect your data sources, and query your Iceberg tables from Cursor or Claude Code. The plugin includes the Contrast MCP connection and a setup skill.

## Get started

Enable Contrast in your client. When prompted, sign in in your browser and select your workspace. Then ask your agent to show which data sources are connected and which tables are ready to query.

Try these prompts once your data is ready.

- Find the orders table and show me revenue by month.
- Check which of my sources are synced and ready to query.

You'll need a Contrast workspace. Your workspace role determines which setup and ingestion actions you can use. Initial sync time depends on your source and data volume.

## Try the plugin locally

- **Cursor.** Copy this folder to `~/.cursor/plugins/local/contrast`, reload Cursor, then check Customize for the Contrast skill and MCP server.
- **Claude Code.** Run `claude --plugin-dir .` from this folder, then open `/mcp` to connect `plugin:contrast-warehouse:contrast`.
- **Direct MCP setup.** Use the [Contrast MCP guide](https://docs.contrastdb.com/mcp) to connect without a plugin bundle.

## Connection and privacy

The plugin connects to `https://contrastdb.com/api/mcp` using browser OAuth. Tool calls send their inputs to Contrast and return authorized workspace data to your client. Connected tables can contain personal data. Source connections and ingestion operations can change workspace state. Warehouse SQL is read-only. The package includes the connection configuration, a Markdown skill, and the Contrast icon. Installation requires no scripts, local service, or API key.

Contrast stores imported data for the workspace. Removing a source stops future syncs. Previously imported data follows the workspace's retention and deletion settings. Diagnostic checks in the skill can also reach the first-party health endpoint at `https://api.contrastdb.com/health`.

[Documentation](https://docs.contrastdb.com/mcp) · [Privacy](https://contrastdb.com/privacy) · [Terms](https://contrastdb.com/terms) · [Support](https://contrastdb.com/support)

## MCP Registry

Contrast is listed in the official MCP Registry as `io.github.contrastdata/contrast`.

## Release checklist

- `server.json`'s version must be bumped alongside the plugin manifests.

## License

The plugin configuration, skill, and documentation are MIT licensed. The Contrast service is subject to its terms. Brand names and logos are reserved for identifying Contrast.
