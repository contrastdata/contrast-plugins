# Contrast Traces

Saves your Claude cloud chats and project threads to Contrast after every turn. Traces are private, with recognized secrets removed.

1. At [claude.ai/customize/plugins](https://claude.ai/customize/plugins), select **Add**, then **Add marketplace**. Enter `contrastdata/contrast-plugins` and add **Contrast Traces**.
2. Create a [personal access token](https://docs.contrastdb.com/trace-intelligence#save-cloud-sessions-automatically) with read and write access.
3. In your Claude cloud environment, add `api.contrastdb.com` to **Allowed domains** and keep package managers allowed. Under **Environment variables**, set `CONTRAST_API_TOKEN` and `CONTRAST_WORKSPACE_ID`.
4. Start a new cloud chat or project thread.

The plugin does nothing on your own computer. To save past cloud chats, see [Import past Claude cloud chats](https://docs.contrastdb.com/trace-intelligence#import-past-claude-cloud-chats).
