# 12306_ticket

基于 [Cursor Agent Skills](https://cursor.com/docs) 的 **12306 火车票查询 Skill**，配合 [12306-mcp](https://github.com/Joooook/12306-mcp) 使用，让 Agent 能查询直达/中转余票、经停站、车站编码等信息。

## 功能

- 查询直达列车余票（支持席别、车次类型、时间范围筛选）
- 查询中转方案（同车换乘 / 异站换乘）
- 查询列车经停站时刻表
- 解析相对日期（明天、下周三等）
- 按用户指定席别（如仅二等座）格式化输出

## 快速开始

### 1. 配置 12306 MCP

在 Cursor 中启用 12306 MCP 服务器。推荐方式（全局 `~/.cursor/mcp.json` 或项目 `.cursor/mcp.json`）：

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

也可使用 SSE 远程 MCP（见 `.cursor/mcp.json.example`）。配置后重启 Cursor，在 **Settings → Tools & MCP** 确认服务为绿色在线。

### 2. 使用 Skill

本仓库 Skill 位于 `.cursor/skills/12306-ticket/`。克隆本仓库并在 Cursor 中打开，Agent 会自动发现该 Skill。

在对话中直接提问，例如：

- 「查明天杭州东到温岭的二等座，直达和中转都要」
- 「G7713 经停哪些站？」
- 「上海到成都，只要高铁，按历时排序」

## 仓库结构

```
12306_ticket/
├── .cursor/
│   ├── mcp.json.example      # MCP 配置示例（不含密钥）
│   └── skills/
│       └── 12306-ticket/
│           ├── SKILL.md      # 主 Skill 指令
│           ├── reference.md  # MCP 工具 API 参考
│           └── examples.md   # 查询示例
├── CONTRIBUTING.md           # 维护指南
└── README.md
```

## 维护

Skill 与 12306-mcp 上游 API 保持同步。修改 Skill 后提交 PR 或 push 到 main 分支即可。详见 [CONTRIBUTING.md](CONTRIBUTING.md)。

## 上游依赖

- [Joooook/12306-mcp](https://github.com/Joooook/12306-mcp) — 12306 MCP 服务器（MIT）

## 许可

MIT
