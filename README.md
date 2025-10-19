# test-ddk-quarkus-mcp-server

## Install
mcp.json file :
```
{
  "servers": {
    "test-ddk-quarkus-mcp-server": {
      "type": "stdio",
      "command": "docker",
      "args": ["run", "-i", "--rm", "gcatrans/test-ddk-quarkus-mcp-server"]
    }
  }
}
```
