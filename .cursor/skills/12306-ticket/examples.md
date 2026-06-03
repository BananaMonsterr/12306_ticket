# 12306 查询示例

## 示例 1：指定席别的直达 + 中转

**用户**：查杭州东到温岭的二等座，直达和中转都要。

**Agent 步骤**：

1. `get-current-date` → `2026-06-03`
2. `get-station-code-by-names` → 杭州东=`HGH`，温岭=`VHH`
3. `get-tickets`（date=2026-06-03, from=HGH, to=VHH, format=json, sortFlag=startTime）
4. `get-interline-tickets`（同上参数, format=json）
5. 从 `prices[]` 中仅提取 `seat_name === "二等座"` 的 `price` 和 `num`
6. 按模板输出表格

**输出片段**：

| 车次 | 出发 | 到达 | 历时 | 二等座票价 | 余票 |
|------|------|------|------|-----------|------|
| G3191 | 22:13 | 23:30 | 1小时17分 | ¥131 | 有 |
| D3107 | 11:26 | 13:12 | 1小时46分 | ¥117 | 1张 |

中转（同车换乘）：

| 方案 | 出发→到达 | 历时 | 中转站 | 等候 | 第1段二等座 | 第2段二等座 | 合计 |
|------|-----------|------|--------|------|------------|------------|------|
| G7713 | 11:40→13:22 | 1小时42分 | 嵊州新昌 | 3分钟 | ¥61（有） | ¥70（有） | ¥131 |

---

## 示例 2：相对日期 + 高铁筛选

**用户**：明天上海到南京，只要高铁，按历时排序。

1. `get-current-date` → 计算明天日期
2. `get-station-code-of-citys` → `"上海|南京"`
3. `get-tickets`（trainFilterFlags=`"G"`, sortFlag=`"duration"`）

---

## 示例 3：经停站查询

**用户**：G7713 明天经停哪些站？

1. `get-current-date` → 计算明天
2. `get-train-route-stations`（trainCode=`"G7713"`, departDate=明天）

---

## 示例 4：城市多站选择

**用户**：从杭州到温州。

1. `get-stations-code-in-city`（city=`"杭州"`）→ 杭州东、杭州南、杭州…
2. `get-station-code-of-citys`（citys=`"温州"`）
3. 默认选杭州东→温州南，若用户有偏好则改用指定站
4. 查询并输出
