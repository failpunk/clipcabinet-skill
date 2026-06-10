# Connecting to ClipCabinet

The agent cannot mint tokens; the user does this once.

1. In ClipCabinet, open Settings then API tokens and mint a token (or use a
   per-client connect card, which mints and sends the token for you).
2. Add the ClipCabinet MCP server to this client using that token. The exact
   endpoint and per-client config are at clipcabinet.com/docs/mcp.

No MCP connection? Use the Markdown fallback: append `.md` to any clip URL or
share URL (for example `https://clipcabinet.com/s/<token>.md`) to read the
transcript, summary, and artifacts as plain Markdown. No token required for a
public share link.
