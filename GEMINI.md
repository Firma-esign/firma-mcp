# Firma.dev MCP context

## Available servers

- `firma-api` provides tools for working with the signed-in user's Firma.dev account, including signing requests, templates, workspaces, and webhooks. It uses OAuth 2.1 with PKCE and requires the user to sign in on first use.
- `firma-docs` searches the Firma.dev documentation and API reference. It requires no sign-in and provides read-only access to the documentation.

## Using the servers

- Query `firma-docs` before writing Firma.dev integration code. Use the documented endpoints, request and response shapes, and authentication requirements.
- When writing code that calls the Firma.dev API directly, use the raw API key as the value of the `Authorization` header and do not use a `Bearer` prefix.
- Use `firma-api` to perform actions on the user's actual account. Confirm the intended workspace if it is unclear.
- Before calling any tool that sends, resends, cancels, or deletes anything, regenerates or expires API keys, rotates webhook secrets, or revokes JWTs, explain the intended action and ask for the user's explicit confirmation. Sending a signing request emails real recipients, and credential changes can break existing integrations.
- Never repeat API keys, webhook signing secrets, JWTs, OAuth tokens, or signing links in chat output unless the user explicitly asks for that specific value.
