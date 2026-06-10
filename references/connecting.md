# Connecting to ClipCabinet

The agent cannot mint tokens; the user does this once.

1. In ClipCabinet, open Settings then API tokens and mint a token (it is a
   Bearer token, prefixed `kg_`), or use a per-client connect card, which mints
   and sends the token for you.
2. Add the ClipCabinet MCP server to this client. It is an HTTP-transport MCP
   server:
   - URL: `https://mcp.clipcabinet.com/mcp`
   - Auth header: `Authorization: Bearer <your token>`

   For exact per-client config (Claude Code, Cursor, VS Code, Codex), see
   clipcabinet.com/docs/mcp.

No MCP connection? Use the Markdown fallback: append `.md` to any clip URL or
share URL (for example `https://clipcabinet.com/s/<token>.md`) to read the
transcript, summary, and artifacts as plain Markdown. No token required for a
public share link.
