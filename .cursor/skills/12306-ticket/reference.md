# 12306 MCP 工具参考

基于 [12306-mcp](https://github.com/Joooook/12306-mcp) 暴露的 MCP 工具。调用前务必读取最新 schema。

## 工具一览

| 工具 | 用途 |
|------|------|
| `get-current-date` | 获取当前日期（Asia/Shanghai），用于解析相对日期 |
| `get-station-code-by-names` | 通过中文**站名**查 `station_code` |
| `get-station-code-of-citys` | 通过中文**城市名**查代表站 `station_code` |
| `get-stations-code-in-city` | 列出城市内所有火车站及编码 |
| `get-station-by-telecode` | 通过 3 位 telecode 查车站详情（调试用） |
| `get-tickets` | 查询直达余票 |
| `get-interline-tickets` | 查询中转余票（最多 10 条） |
| `get-train-route-stations` | 查询列车经停站时刻 |

---

## get-current-date

无参数。返回 `yyyy-MM-dd` 格式当前日期。

---

## get-station-code-by-names

```json
{ "stationNames": "杭州东|温岭" }
```

返回各站 `station_code` 与 `station_name`。多个站用 `|` 分隔。

---

## get-station-code-of-citys

```json
{ "citys": "杭州|上海" }
```

返回城市代表站的 `station_code`。用户提供城市名而非具体站名时使用。

---

## get-stations-code-in-city

```json
{ "city": "杭州" }
```

返回该城市所有火车站列表。

---

## get-tickets

**必填**：`date`, `fromStation`, `toStation`（均为 station_code 和 yyyy-MM-dd）

| 参数 | 默认 | 说明 |
|------|------|------|
| `format` | `text` | `text` / `csv` / `json`（推荐 json） |
| `sortFlag` | — | `startTime` / `arriveTime` / `duration` |
| `sortReverse` | `false` | 逆序 |
| `trainFilterFlags` | — | `G`/`D`/`Z`/`T`/`K`/`O`/`F`/`S`，可组合 |
| `earliestStartTime` | `0` | 最早出发小时 0–24 |
| `latestStartTime` | `24` | 最迟出发小时 0–24 |
| `limitedNum` | `0` | 返回条数限制，0=不限 |

**json 返回字段（每趟车）**：

- `start_train_code` — 车次
- `start_time` / `arrive_time` — 到发时刻
- `lishi` — 历时
- `from_station` / `to_station` — 站名
- `prices[]` — 各席别：`seat_name`, `price`, `num`（余票）, `discount`

**席别名称**：商务座、一等座、二等座、优选一等座、无座

---

## get-interline-tickets

**必填**：`date`, `fromStation`, `toStation`

| 参数 | 默认 | 说明 |
|------|------|------|
| `format` | `text` | `text` / `json` |
| `limitedNum` | `10` | 返回条数 |
| `middleStation` | — | 指定中转站 station_code |
| `showWZ` | `false` | 是否显示无座 |
| `sortFlag` | — | 同 get-tickets |
| `trainFilterFlags` | — | 同 get-tickets |

**json 返回字段（每条方案）**：

- `start_time` / `arrive_time` / `lishi` — 全程
- `middle_station_name` — 中转站
- `wait_time` — 候车时间
- `same_train` / `same_station` — 是否同车/同站换乘
- `ticketList[]` — 各段详情，含 `prices[]`

---

## get-train-route-stations

**必填**：`trainCode`, `departDate`

查询指定日期某趟列车的全部经停站、到发时刻、停留时间。
