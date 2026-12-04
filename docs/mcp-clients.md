# Connect an MCP client to Pear

Connect a provider in your [Pear dashboard](https://pearmcp.com/dashboard) and create an API key in Settings. Each client below connects directly to `https://pearmcp.com/api/mcp` using Streamable HTTP. Keep the key in your private user settings or the client's secret prompt. Only grant access to the person who owns the connected accounts.

| Client | Where to add Pear | Authentication |
| --- | --- | --- |
| Zed | Open **Settings → AI → MCP Servers → Add Server → Add Remote Server**. Enter the endpoint. | Add the header `Authorization` with the value `Bearer ` followed by your private key. [Zed instructions](https://zed.dev/docs/ai/mcp) |
| Raycast | Run **Install MCP Server**, choose HTTP and enter the endpoint. Raycast requires a plan that includes MCP. | Leave OAuth fields empty and enter the same bearer header. [Raycast manual](https://manual.raycast.com/ai/model-context-protocol) |
| VS Code with GitHub Copilot | Run **MCP: Open User Configuration**. Merge the example below into your user configuration. | VS Code prompts for the key. [VS Code instructions](https://code.visualstudio.com/docs/agent-customization/mcp-servers) |
| Goose | In **Settings → Extensions**, add a custom **Streamable HTTP** extension named Pear. Enter the endpoint. | Enter the bearer header in your private extension configuration. [Pear setup for Goose](https://pearmcp.com/guides/goose) |
| Windsurf / legacy Cascade | Open Cascade's MCP config from its Actions menu. Add a `pear` entry in `mcpServers` using `serverUrl` for the endpoint. | Set `Authorization` to `Bearer ${env:PEAR_API_KEY}` under `headers` and start the editor with the variable set. [Cascade setup](https://pearmcp.com/guides/windsurf) |
| Devin Local / CLI | Add a `pear` entry under `mcpServers` in your personal `~/.config/devin/mcp_config.json`. Set `url` to the endpoint and `transport` to `http`. | Add the bearer header under `headers`. Only enter a personal key where you control who can invoke the server. [Devin setup](https://pearmcp.com/guides/devin) |
| Cline | Use the installation file for the Cline extension or CLI. | [Cline installation](../llms-install.md) |

## VS Code user configuration

```json
{
  "inputs": [
    { "type": "promptString", "id": "pear-key", "description": "Pear API key", "password": true }
  ],
  "servers": {
    "pear": {
      "type": "http",
      "url": "https://pearmcp.com/api/mcp",
      "headers": { "Authorization": "Bearer ${input:pear-key}" }
    }
  }
}
```

After adding Pear, start the server and open the client's tool list. Ask the client to run `pear_provider_status` to check which provider services your connection can use. Revoke the key in Pear Settings when you disconnect.
