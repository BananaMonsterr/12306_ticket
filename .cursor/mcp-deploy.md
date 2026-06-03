# 12306 MCP 部署参考

本文件记录 [12306-mcp](https://github.com/Joooook/12306-mcp) 支持的部署方式，供 Cursor MCP 配置参考。

## npx stdio（推荐）

```json
{
  "mcpServers": {
    "12306-mcp": {
      "command": "npx",
      "args": ["-y", "12306-mcp"]
    }
  }
}
```

## HTTP 模式

启动服务：

```bash
npx -y 12306-mcp --port 8080
```

Cursor 配置（SSE/HTTP，具体 URL 取决于部署）：

```json
{
  "mcpServers": {
    "12306-mcp": {
      "url": "http://127.0.0.1:8080/sse"
    }
  }
}
```

## Docker

```bash
# stdio
docker build . -t 12306-mcp
docker run --rm -it 12306-mcp npx 12306-mcp

# HTTP
docker run -p 8080:8080 -d 12306-mcp npx 12306-mcp --port 8080
```

## 验证

配置后重启 Cursor，在 **Settings → Tools & MCP** 确认 `12306-mcp` 显示绿色在线。

可用 8 个工具：`get-current-date`、`get-stations-code-in-city`、`get-station-code-of-citys`、`get-station-code-by-names`、`get-station-by-telecode`、`get-tickets`、`get-interline-tickets`、`get-train-route-stations`。
