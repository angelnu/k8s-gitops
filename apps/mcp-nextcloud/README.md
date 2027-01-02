# mcp-nextcloud

The **Nextcloud MCP** — a remote [MCP](https://modelcontextprotocol.io) server
exposing a Nextcloud account (files/WebDAV, calendars/CalDAV, shares/OCS, Talk)
as MCP tools — deployed here and made available over **OIDC SSO via Authentik**.

- Image: `ghcr.io/angelnu/nextcloud-mcp` (built from
  https://github.com/angelnu/nextcloud-mcp, a fork of
  raychao-oao/nextcloud-mcp with OIDC bearer passthrough + a generic OAuth
  Code+PKCE proxy).
- Host: `mcp-nextcloud.${CLUSTER_SHORT_DOMAIN}` (Gateway API HTTPRoute, parent
  `envoy-gateway/main`).

## How the SSO works

The MCP runs its own **OAuth 2.0 Code+PKCE proxy** in front of Authentik
(RFC 9728/8414/7591). An MCP client (OpenCode, LibreChat, Claude…) configured
with `oauth:{}` discovers the flow, runs the login in the browser, and receives
a token the server then forwards to Nextcloud. Nextcloud validates it with the
`user_oidc` app (`--check-bearer`). No app password, no client secret on the
client.

## Manual step required (Authentik)

Because the proxy reuses the **same** OIDC client as Nextcloud (`nextcloud`),
Authentik's `nextcloud-app` provider must allow one extra redirect URI:

```
https://mcp-nextcloud.${CLUSTER_SHORT_DOMAIN}/auth/callback
```

Add it to Applications → Providers → `nextcloud-app` → **Redirect URIs**
(regex `https://<your-domain>/auth/callback` is fine).

## Not an app password

Unlike the header/app-password modes, clients are configured with `oauth:{}`
only — see the server README for the env contract.
