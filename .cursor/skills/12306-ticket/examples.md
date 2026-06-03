# 12306 查询示例

基于 12306-mcp 官方 [principle.md](https://github.com/Joooook/12306-mcp/blob/main/docs/principle.md) 流程整理。

## 示例 1：指定席别的直达 + 中转

**用户**：查杭州东到温岭的二等座，直达和中转都要。

**Agent 步骤**：

1. `get-current-date` → `2026-06-03`
2. `get-station-code-by-names("杭州东|温岭")` → HGH, VHH
3. `get-tickets(date, from=HGH, to=VHH, format=json, sortFlag=startTime)`
4. `get-interline-tickets(同上, format=json)`
5. 从 `prices[]` 过滤 `seat_name === "二等座"`
6. 按模板输出

**直达输出片段**：

| 车次 | 出发 | 到达 | 历时 | 二等座票价 | 余票 |
|------|------|------|------|-----------|------|
| G3191 | 22:13 | 23:30 | 1小时17分 | ¥131 | 有 |
| D3107 | 11:26 | 13:12 | 1小时46分 | ¥117 | 1张 |

**中转（同车换乘）**：

| 方案 | 出发→到达 | 历时 | 中转站 | 等候 | 第1段二等座 | 第2段二等座 | 合计 |
|------|-----------|------|--------|------|------------|------------|------|
| G7713 | 11:40→13:22 | 1小时42分 | 嵊州新昌 | 3分钟 | ¥61（有） | ¥70（有） | ¥131 |

---

## 示例 2：相对日期 + 高铁筛选

**用户**：明天上海到南京，只要高铁，按历时排序。

```
1. get-current-date → 计算明天
2. get-station-code-of-citys("上海|南京")
3. get-tickets(trainFilterFlags="G", sortFlag="duration", format=json)
```

---

## 示例 3：经停站查询

**用户**：G7713 明天经停哪些站？

```
1. get-current-date → 计算明天
2. get-train-route-stations(trainCode="G7713", departDate=明天)
```

---

## 示例 4：城市多站选择

**用户**：从杭州到温州。

```
1. get-stations-code-in-city("杭州") → 杭州东、杭州南、杭州…
2. get-station-code-of-citys("温州")
3. 默认杭州东→温州南；用户有偏好则改用指定站
4. get-tickets 查询
```

---

## 示例 5：指定中转站（来自官方文档）

**用户**：深圳到拉萨，经过西安中转。

```
1. get-station-code-of-citys("深圳|拉萨") → SZQ, LSO
2. get-station-code-by-names("西安") → XAY
3. get-interline-tickets(from=SZQ, to=LSO, middleStation=XAY, format=json)
4. 输出两段行程及合计票价
```

---

## 示例 6：复兴号 + 时间范围

**用户**：后天北京南到上海虹桥，复兴号，只要 8 点到 18 点出发的。

```
1. get-current-date → 计算后天
2. get-station-code-by-names("北京南|上海虹桥")
3. get-tickets(
     trainFilterFlags="F",
     earliestStartTime=8,
     latestStartTime=18,
     sortFlag="startTime",
     format=json
   )
```

---

## 示例 7：CSV 导出

**用户**：导出明天杭州东到温岭全部车次表格。

```
1. get-current-date → 明天
2. get-station-code-by-names("杭州东|温岭")
3. get-tickets(format="csv", sortFlag="startTime")
```

`csv` 格式仅 `get-tickets` 支持。

---

## 示例 8：经停站 + 查票联动

**用户**：G7713 明天从杭州东到温岭，经停哪些站？二等座还有吗？

```
1. get-current-date → 明天
2. get-station-code-by-names("杭州东|温岭")
3. get-tickets(trainFilterFlags="", format=json) → 确认 G7713 存在并看余票
4. get-train-route-stations(trainCode="G7713", departDate=明天)
5. 合并输出经停站 + 二等座余票
```
