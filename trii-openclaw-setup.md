# Connecting OpenClaw to Trii MCP

This note records the working Trii OAuth setup for OpenClaw, including the SSH tunnel used to complete sign-in.

## Connection details

- Trii MCP server: `https://mcp.trii.ws/mcp`
- Transport: Streamable HTTP
- Authentication: OAuth
- OAuth client metadata: `https://delasalada.github.io/public-assets/trii-client-metadata.json`
- Requested scopes: `profile:read balance:read portfolio:read profits:read movements:read market:read` (read-only)

The metadata document is a public OAuth client description. It must list the exact callback URI OpenClaw uses. Never put access tokens, refresh tokens, or other credentials in the public repo.

## Why localhost and the SSH tunnel were needed

OAuth sign-in redirects the browser to a callback URL. The working callback used OpenClaw's localhost address on port `18989`. Since OpenClaw was running on a remote machine, an SSH tunnel forwarded the browser's local port to that machine.

Keep the tunnel open during sign-in. Once OpenClaw saves the OAuth credentials, the tunnel is not normally needed for Trii MCP requests: OpenClaw uses the saved access token and refresh token. You may need to sign in again if credentials are revoked, expire, or are cleared.

## Start the SSH tunnel

From the computer where the browser is running, open a terminal and run:

```bash
ssh -N -L 18989:127.0.0.1:18989 <ssh-user>@192.168.1.37
```

Replace `<ssh-user>` with the SSH username for the OpenClaw server. Leave this command running until authorization finishes.

This forwards local port `18989` to port `18989` on the SSH server. If the host/container port mapping changes, update the right-hand port to the port OpenClaw is reachable on from the SSH server. In the browser, use the localhost callback port specified by the fresh OpenClaw login link.

## OpenClaw configuration

The Trii server entry should be equivalent to:

```json
{
  "url": "https://mcp.trii.ws/mcp",
  "transport": "streamable-http",
  "auth": "oauth",
  "oauth": {
    "scope": "profile:read balance:read portfolio:read profits:read movements:read market:read",
    "clientMetadataUrl": "https://delasalada.github.io/public-assets/trii-client-metadata.json"
  }
}
```

The Gateway callback origin must match the callback used for login. In the working setup, the browser-facing origin was `http://localhost:18989`, producing a callback like:

```text
http://localhost:18989/oauth/mcp/callback
```

The public metadata document must include that exact callback URI. If changing the port or callback path, update the metadata and OpenClaw settings to match before starting a fresh login.

## Sign in

1. Start the SSH tunnel.
2. Start a fresh Trii OAuth login from OpenClaw.
3. Open the newly generated authorization link and approve it.
4. The browser redirects to the localhost callback through the SSH tunnel.
5. Verify the connection with a read-only Trii call, such as `get_profile`.

Use a newly generated link for each attempt. Old links or callback URLs can be expired or already used. If sign-in fails, check that the callback in the generated link exactly matches one in the currently published metadata document.

## Security reminder

OAuth tokens are credentials. Do not paste them into chat, commit them, or put them in the public assets repo. Tokens previously pasted into chat should be revoked and replaced.
