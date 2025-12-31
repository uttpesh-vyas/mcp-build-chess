
# MCP Server Deployment

## MCP Installation
add the following the json config file

```json
{
  "mcpServers": {
    "server": {
      "command": "uvx",
      "args": [
        "--from",
        "git+https://github.com/uttpesh-vyas/mcp-build-chess.git",
        "chess"
      ]
    }
  }
}
```