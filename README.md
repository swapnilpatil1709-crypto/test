# Robinhood Trading MCP

This repository registers the [Robinhood](https://robinhood.com) trading
[Model Context Protocol](https://modelcontextprotocol.io) (MCP) server so that
Claude Code — and any other MCP-aware client — can use Robinhood's trading tools.

## Server

| | |
|---|---|
| Name | `robinhood-trading` |
| Transport | Streamable HTTP |
| URL | `https://agent.robinhood.com/mcp/trading` |
| Auth | OAuth (browser sign-in to your Robinhood account) |

The configuration lives in [`.mcp.json`](./.mcp.json), which Claude Code loads
automatically for any session started in this directory.

## Setup

1. Open Claude Code in this repository. It reads `.mcp.json` on startup and
   discovers the `robinhood-trading` server.
2. Approve the project MCP server when prompted (project-scoped servers require
   a one-time trust confirmation).
3. Run `/mcp` and authenticate `robinhood-trading`. This opens Robinhood's
   OAuth flow in your browser; sign in and grant access.
4. Once connected, `/mcp` lists the trading tools the server exposes.

### Using it from another MCP client

Point the client at the remote server directly:

```bash
claude mcp add --transport http robinhood-trading https://agent.robinhood.com/mcp/trading
```

## Notes

- Authentication is handled entirely by Robinhood's OAuth flow — no API keys,
  tokens, or credentials are stored in this repository.
- This server places real trades against a live brokerage account. Review every
  order-related tool call before approving it.
