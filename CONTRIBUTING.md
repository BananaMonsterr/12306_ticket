# 维护指南

## 何时更新 Skill

- [12306-mcp](https://github.com/Joooook/12306-mcp) 发布新版本，新增/变更 MCP 工具或参数
- 12306 席别名称或返回字段发生变化
- 用户反馈输出格式需改进
- 新增常见查询场景（可补充到 `examples.md`）

## 修改流程

1. 在 `.cursor/skills/12306-ticket/` 下编辑对应文件
2. 本地用 Cursor 打开本仓库，实测 MCP 查询是否正常
3. 提交 commit，push 到 GitHub

## 文件职责

| 文件 | 内容 |
|------|------|
| `SKILL.md` | Agent 工作流、输出模板、注意事项（保持 <500 行） |
| `reference.md` | MCP 工具参数与返回字段 |
| `examples.md` | 端到端查询示例 |
| `.cursor/mcp.json.example` | MCP 配置模板 |

## 同步上游

定期检查 [12306-mcp releases](https://github.com/Joooook/12306-mcp/releases) 与 [tools 定义](https://github.com/Joooook/12306-mcp/tree/main)，确保 `reference.md` 与最新 API 一致。

## Commit 规范

```
feat(skill): 添加经停站查询示例
fix(skill): 修正席别过滤逻辑说明
docs: 更新 MCP 配置说明
```
