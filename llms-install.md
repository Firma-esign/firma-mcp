# Install Firma.dev MCP servers in Cline

Follow these steps to configure both hosted Firma.dev MCP servers for the user. Both servers use Streamable HTTP. No local server process, build step, dependencies, or API key are required.

## 1. Locate the MCP settings

Use the MCP settings JSON for the user's active Cline client. In the IDE extension, open **MCP Servers**, select **Configure**, and click **Configure MCP Servers**. For Cline CLI, the default file is `~/.cline/data/settings/cline_mcp_settings.json`. Use `CLINE_MCP_SETTINGS_PATH` if it is set.

## 2. Add both servers

Read the current settings before editing. Add the following two entries under `mcpServers`, creating that object if necessary. Preserve other server entries and unrelated settings.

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

If either server is already configured, ensure it uses the URL and transport shown above and is enabled. Keep automatic tool approval disabled for both servers. Remove any `Authorization` header from existing `firma-api` or `firma-docs` entries. Cline handles authentication through OAuth for `firma-api`, and `firma-docs` requires no authentication. Save the settings and allow Cline to connect.

## 3. Complete OAuth sign-in

- In the IDE extension, ask the user to select **Authorize OAuth** for `firma-api` in Cline.
- For Cline CLI, run `cline mcp` to open the MCP wizard, then select **Authorize OAuth** for `firma-api` to run browser authorization.

Ask the user to complete the browser sign-in with their Firma.dev account. This server uses OAuth 2.1 with PKCE. Do not request an API key or add authentication headers to the MCP configuration.

`firma-docs` requires no sign-in.

## 4. Verify the installation

List the available tools for `firma-api` and `firma-docs` in Cline. Confirm that both servers are connected and their tools are available. If either server is missing tools, check the URL, transport, enabled state, and OAuth status for `firma-api`.

Report which servers are connected to the user. If sign-in is pending, report that `firma-api` still requires authorization. Verify the installation through tool listing alone.

`firma-api` operates on the user's actual account. Ask for the user's explicit confirmation before any action that sends, resends, cancels, or deletes anything, regenerates or expires API keys, rotates webhook secrets, or revokes JWTs. Sending a signing request emails real recipients, and credential changes can break existing integrations.

Never repeat API keys, webhook signing secrets, JWTs, OAuth tokens, or signing links in chat output unless the user explicitly asks for that specific value.
