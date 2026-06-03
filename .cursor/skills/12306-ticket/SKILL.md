---
name: 12306-ticket
description: >-
  查询中国铁路12306火车票余票、中转方案、经停站与车站编码。基于12306-mcp MCP服务器，
  支持直达/中转/经停站查询、席别过滤、车次类型筛选与相对日期解析。
  在用户提到12306、火车票、高铁、动车、余票、中转、经停站、抢票、查票时使用。
---

# 12306 火车票查询

基于 [12306-mcp](https://github.com/Joooook/12306-mcp) 的 Cursor Agent Skill。MCP 服务启动时从 12306 加载全国车站数据，暴露 8 个工具供 Agent 调用。

## 前置条件

1. 12306 MCP 已在 Cursor 启用（Settings → Tools & MCP 显示在线）
2. 调用 MCP 工具前**必须先读取工具 schema**（`mcps/<server>/tools/*.json`）
3. **严禁**在 `get-tickets` / `get-interline-tickets` 中直接使用中文站名，须先获取 `station_code`

## MCP 工具分层

```
基础工具层（解析输入）
├── get-current-date              当前日期（Asia/Shanghai）
├── get-stations-code-in-city     城市 → 所有车站列表
├── get-station-code-of-citys     城市 → 代表站（与城市同名的站）
├── get-station-code-by-names     站名 → station_code
└── get-station-by-telecode       telecode → 车站详情

核心工具层（查票，依赖 station_code）
├── get-tickets                   直达余票
├── get-interline-tickets         中转余票（最多 10 条）
└── get-train-route-stations      列车经停站
```

## 标准查询流程

```
任务进度：
- [ ] 1. 解析日期（相对日期先调 get-current-date）
- [ ] 2. 解析车站编码（见下方决策树）
- [ ] 3. 查询直达余票 get-tickets
- [ ] 4. 查询中转方案 get-interline-tickets（若用户需要）
- [ ] 5. 按用户要求过滤席别/车次并格式化输出
```

### Step 1：解析日期

| 用户输入 | 处理方式 |
|---------|---------|
| 具体日期 | 直接用 `yyyy-MM-dd` |
| 今天/明天/后天/下周X | 先调 `get-current-date`，再计算 |

日期不能早于当前日期（12306 API 限制）。

### Step 2：车站编码决策树

```
用户提供的是？
├── 具体站名（杭州东、上海虹桥）
│   └── get-station-code-by-names("杭州东|温岭")
├── 城市名（杭州、上海）
│   ├── 用户未指定具体站 → get-station-code-of-citys("杭州|上海")
│   └── 需列出城市所有站供选择 → get-stations-code-in-city("杭州")
└── 已知 telecode（HGH、VHH）
    └── 可选 get-station-by-telecode 验证
```

**多站查询**：参数用 `|` 分隔，如 `"北京南|上海虹桥"`。

**城市默认站策略**（用户未指定时）：

| 城市 | 默认站 |
|------|--------|
| 杭州 | 杭州东 |
| 上海 | 上海虹桥 |
| 北京 | 北京南 |
| 广州 | 广州南 |
| 深圳 | 深圳北 |
| 其他 | 用 `get-station-code-of-citys` 返回的代表站 |

### Step 3：查询直达余票

```json
{
  "date": "2026-06-03",
  "fromStation": "HGH",
  "toStation": "VHH",
  "format": "json",
  "sortFlag": "startTime"
}
```

**车次筛选 `trainFilterFlags`**（可组合）：

| 标志 | 含义 |
|------|------|
| G | 高铁/城际 |
| D | 动车 |
| Z | 直达特快 |
| T | 特快 |
| K | 快速 |
| O | 其他 |
| F | 复兴号 |
| S | 智能动车组 |

**时间筛选**：`earliestStartTime` / `latestStartTime`（0–24 小时）。

**排序**：`startTime`（出发）/ `arriveTime`（到达）/ `duration`（历时）；`sortReverse: true` 逆序。

### Step 4：查询中转余票

用户要求中转时调用 `get-interline-tickets`：

- 默认返回前 **10** 条（`limitedNum` 最大 10）
- `middleStation`：用户指定中转城市/站时，先解析为 station_code 再传入
- `same_train: true` 表示**同车换乘**，无需下车换车
- `showWZ: true` 仅在用户要无座时开启

### Step 5：格式化输出

**席别过滤**：用户指定席别（如「只要二等座」）时，仅从 `prices[]` 提取对应 `seat_name` 的 `price` 和 `num`。

**余票 `num` 含义**：`"有"`=有票，`"无"`=无票，数字=剩余张数。

**输出模板**：

```markdown
## 12306 查询：{出发站} → {到达站}（{日期}）

### 直达方案
| 车次 | 出发 | 到达 | 历时 | {席别}票价 | 余票 |
|------|------|------|------|-----------|------|

### 中转方案
| 方案 | 出发→到达 | 历时 | 中转站 | 等候 | 各段{席别} | 合计 |
|------|-----------|------|--------|------|-----------|------|
```

末尾补充：最快、最便宜、余票紧张车次（如有）。注明查询日期。

## 经停站查询

调用 `get-train-route-stations`：

- `trainCode`：车次号（如 `"G7713"`）
- `departDate`：出发日期

返回经停站列表：站名、到达时间、出发时间、停留时间。

## 常见场景速查

| 用户说法 | 关键参数 |
|---------|---------|
| 只要高铁 | `trainFilterFlags: "G"` |
| 复兴号 | `trainFilterFlags: "F"` 或 `"GF"` |
| 只要白天 | `earliestStartTime: 6, latestStartTime: 18` |
| 历时最短 | `sortFlag: "duration"` |
| 经西安中转 | 先解析西安站码 → `middleStation` |
| 导出表格 | `format: "csv"`（仅 get-tickets） |

## 注意事项

- 12306 数据实时变化，输出注明查询日期
- 中转最多 10 条，超出需告知用户
- 同车换乘与直达车次可能重合，提示优先选直达
- 未指定日期默认查**当天**
- MCP 内部通过 12306 Cookie 访问官方 API，无需用户登录 12306

## 延伸阅读

- 工具 API 完整参数：[reference.md](reference.md)
- 端到端示例：[examples.md](examples.md)
- 服务架构与数据流：[architecture.md](architecture.md)
