# MCP: register the Tenzro server in a client

Most MCP clients that support remote servers keep them in a JSON settings file under an `mcpServers` key. The exact file and key names depend on the client; the entry looks like this:

```json
{
  "mcpServers": {
    "tenzro": {
      "type": "http",
      "url": "https://mcp.tenzro.com/mcp"
    }
  }
}
```

The client must support Streamable HTTP and MCP revision 2026-07-28. Read tools (for example `get_node_status`, `get_block`, `list_models`, `get_balance`) need no authentication; tools that move money or change state need a bearer token.

## What was verified

The JSON parses (`scripts/check_recipes.py`). On 7 Dec 2026 the endpoint answered `server/discover` and an unauthenticated `get_node_status` call with HTTP 200 (see the previous recipe); a particular MCP client was not driven here.

Source: [Connect an MCP client](https://www.tenzro.com/tutorials/connect-an-mcp-client), step 2.
