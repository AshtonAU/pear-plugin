# Install Pear in Cline

Pear runs at `https://pearmcp.com/api/mcp`. It uses Streamable HTTP and a bearer API key. The server runs on Pear's infrastructure.

Connect a provider in the [Pear dashboard](https://pearmcp.com/dashboard), then create a key in Settings. Supply `PEAR_API_KEY` privately to the process that starts Cline. Never paste the key in a chat or commit it to a repository.

## Cline IDE extension

Open **MCP Servers → Configure → Configure MCP Servers**. Merge this entry into the existing `mcpServers` object in the user's Cline MCP settings. Preserve other entries and keep the environment reference literal.

```json
{
  "mcpServers": {
    "pear": {
      "type": "streamableHttp",
      "url": "https://pearmcp.com/api/mcp",
      "headers": { "Authorization": "Bearer ${env:PEAR_API_KEY}" },
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Restart the editor if you changed its environment. Open the Pear entry in MCP Servers and check that it lists `pear_provider_status`. Leave provider records alone during installation.

## Cline CLI

The CLI saves the resolved header in its private user settings. Run the command in the current user's private Cline profile with shell tracing off. Keep the environment reference in the command and suppress the installer's config output.

```sh
umask 077
cline mcp install pear https://pearmcp.com/api/mcp --transport http --header "Authorization: Bearer ${PEAR_API_KEY:?Set PEAR_API_KEY privately first}" --yes >/dev/null
```

Open the MCP panel to check that Pear is connected and lists tools, including `pear_provider_status`. Do not print or attach the MCP settings file. If Pear returns 401, replace the key in the private configuration and restart Cline.
