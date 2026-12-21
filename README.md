# Firma.dev MCP servers

<img src="assets/firma-logo-400.png" alt="Firma.dev logo" width="100" height="100">

This repository contains configuration for connecting AI assistants to the two hosted Firma.dev Model Context Protocol (MCP) servers. Both servers run at Firma.dev and use Streamable HTTP. There is nothing to build or run locally.

## Servers

| Server name | Server URL | Authentication | Purpose |
| --- | --- | --- | --- |
| `firma-api` | `https://mcp.firma.dev/mcp` | OAuth 2.1 with PKCE | Tools across signing requests, templates, workspaces, webhooks, and other account operations. |
| `firma-docs` | `https://docs.firma.dev/mcp` | None | Search the Firma.dev documentation and API reference. |

## Install in Gemini CLI

Git must be installed because Gemini CLI clones the repository. Install the extension from your terminal.

```bash
gemini extensions install https://github.com/Firma-esign/firma-mcp
```

The extension configures both MCP servers and loads [GEMINI.md](GEMINI.md) as model context. Start Gemini CLI or restart your existing session. On first use of `firma-api`, follow the browser prompts to sign in with your Firma.dev account. `firma-docs` requires no sign-in.

## Install in Cline

### Remote Servers tab

1. Open **MCP Servers** in the Cline panel and select the **Remote Servers** tab.
2. Fill in the following fields for each server and click **Add Server**.

   | Server Name | Server URL | Transport Type |
   | --- | --- | --- |
   | `firma-api` | `https://mcp.firma.dev/mcp` | Streamable HTTP |
   | `firma-docs` | `https://docs.firma.dev/mcp` | Streamable HTTP |

3. Select **Authorize OAuth** for `firma-api` and sign in with your Firma.dev account in the browser. `firma-docs` requires no sign-in.
4. Verify that both servers are connected and their tools appear in Cline.

### MCP settings JSON

Alternatively, open **MCP Servers**, select the **Configure** tab, then click **Configure MCP Servers**. Add the following entries to your MCP settings JSON, preserving any existing servers.

```json
{
  "mcpServers": {
    "firma-api": {
      "type": "streamableHttp",
      "url": "https://mcp.firma.dev/mcp",
      "disabled": false,
      "autoApprove": []
    },
    "firma-docs": {
      "type": "streamableHttp",
      "url": "https://docs.firma.dev/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

Remove any `Authorization` header from existing `firma-api` or `firma-docs` entries. Cline handles authentication through OAuth for `firma-api`, and `firma-docs` requires no authentication. Save the settings and select **Authorize OAuth** for `firma-api`. Complete the browser sign-in and check that tools appear for both servers.

For agent-led setup, see [llms-install.md](llms-install.md).

## Other MCP clients

See the [MCP integration guide](https://docs.firma.dev/guides/mcp) for setup instructions for other clients, including the following.

- Claude Code, Claude Desktop, and Claude.ai
- ChatGPT
- Grok Build (formerly Cursor)
- GitHub Copilot
- OpenAI Codex

## Authentication and account access

`firma-api` uses OAuth 2.1 with PKCE. Sign in with your [Firma.dev account](https://app.firma.dev) to grant the client access. No API key is required in the MCP configuration. Tools operate on your actual account and can read and modify data, subject to your account access. After signing in, select the workspace you want to use or specify its ID when making requests.

`firma-docs` provides read-only access to the public documentation and requires no authentication. Use it when generating integration code to check the API reference and examples.

## Safety

- Sending a signing request sends emails to real recipients. Review the intended recipients and request details before approving a send.
- Ask for the user's explicit confirmation before sending, resending, cancelling, or deleting data, regenerating or expiring API keys, rotating webhook secrets, or revoking JWTs. Credential changes can break existing integrations.
- Never repeat API keys, webhook signing secrets, JWTs, OAuth tokens, or signing links in chat output unless the user explicitly asks for that specific value.

## Links

- [Firma.dev](https://firma.dev)
- [Documentation](https://docs.firma.dev)
- [Account dashboard](https://app.firma.dev)

## License

The configuration and instructions in this repository are available under the [MIT License](LICENSE).
