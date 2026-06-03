# 12306 MCP 工具参考

基于 [12306-mcp v1.x](https://github.com/Joooook/12306-mcp) 源码与 [principle.md](https://github.com/Joooook/12306-mcp/blob/main/docs/principle.md) 整理。调用前务必读取最新 MCP schema。

## 服务启动与数据索引

12306-mcp 启动时从 12306 官网加载全国车站，构建四个内存索引：

| 索引 | 映射关系 | 对应工具 |
|------|---------|---------|
| `STATIONS` | telecode → 完整车站信息 | `get-station-by-telecode` |
| `CITY_STATIONS` | 城市名 → 该城市所有车站[] | `get-stations-code-in-city` |
| `CITY_CODES` | 城市名 → 与城市同名的代表站 | `get-station-code-of-citys` |
| `NAME_STATIONS` | 车站名 → station_code | `get-station-code-by-names` |

---

## 工具一览

| 工具 | 层级 | 用途 |
|------|------|------|
| `get-current-date` | 基础 | 上海时区当前日期 |
| `get-stations-code-in-city` | 基础 | 城市内所有火车站 |
| `get-station-code-of-citys` | 基础 | 城市代表站编码 |
| `get-station-code-by-names` | 基础 | 站名 → 编码 |
| `get-station-by-telecode` | 基础 | telecode → 详情 |
| `get-tickets` | 核心 | 直达余票 |
| `get-interline-tickets` | 核心 | 中转余票 |
| `get-train-route-stations` | 核心 | 经停站时刻 |

---

## get-current-date

无参数。返回 `yyyy-MM-dd`（Asia/Shanghai, UTC+8）。

用于解析「明天」「后天」「下周三」等相对日期。

---

## get-station-code-by-names

通过**具体中文站名**查 `station_code`。

```json
{ "stationNames": "杭州东|温岭" }
```

- 多站用 `|` 分隔
- 精确匹配 `NAME_STATIONS` 索引
- 返回：`{ "杭州东": { "station_code": "HGH", "station_name": "杭州东" }, ... }`

---

## get-station-code-of-citys

通过**城市名**查代表站（与城市同名的那个站）。

```json
{ "citys": "北京|上海" }
```

- 多城市用 `|` 分隔
- 查 `CITY_CODES` 索引
- 用户提供城市而非具体站名时使用

---

## get-stations-code-in-city

列出城市内**所有**火车站。

```json
{ "city": "杭州" }
```

- 查 `CITY_STATIONS` 索引
- 一个城市多站时，供 Agent 帮用户选择

---

## get-station-by-telecode

通过 3 位 `station_telecode` 查完整信息（拼音、所属城市等）。

```json
{ "stationTelecode": "HGH" }
```

一般对话流程较少直接触发，用于调试或已知 telecode 时验证。

---

## get-tickets

查询直达余票。内部调用 12306 `/otn/leftTicket/query`。

**必填**：`date`, `fromStation`, `toStation`

| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `date` | string | — | `yyyy-MM-dd`，不早于当天 |
| `fromStation` | string | — | 出发站 station_code |
| `toStation` | string | — | 到达站 station_code |
| `format` | string | `text` | `text` / `csv` / `json` |
| `sortFlag` | string | — | `startTime` / `arriveTime` / `duration` |
| `sortReverse` | boolean | `false` | 逆序 |
| `trainFilterFlags` | string | — | `G`/`D`/`Z`/`T`/`K`/`O`/`F`/`S`，可组合 |
| `earliestStartTime` | number | `0` | 最早出发小时 0–24 |
| `latestStartTime` | number | `24` | 最迟出发小时 0–24 |
| `limitedNum` | number | `0` | 返回条数，0=不限 |

### json 返回字段（每趟车）

| 字段 | 说明 |
|------|------|
| `start_train_code` | 车次号 |
| `start_time` / `arrive_time` | 到发时刻 |
| `start_date` / `arrive_date` | 到发日期 |
| `lishi` | 历时 |
| `from_station` / `to_station` | 站名 |
| `from_station_telecode` / `to_station_telecode` | 站码 |
| `prices[]` | 席别列表 |
| `dw_flag[]` | 标签：静音车厢、复兴号、智能动车组、老年优惠等 |

### prices[] 字段

| 字段 | 说明 |
|------|------|
| `seat_name` | 席别：商务座、一等座、二等座、优选一等座、无座 |
| `short` | 缩写：swz/zy/ze/wz |
| `price` | 票价（元） |
| `num` | 余票：`"有"` / `"无"` / 数字 |
| `discount` | 折扣百分比，null 表示无折扣 |

---

## get-interline-tickets

中转换乘查询。内部调用 12306 `/lcquery/queryU`。**最多返回 10 条**。

**必填**：`date`, `fromStation`, `toStation`

| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `middleStation` | string | — | 指定中转站 station_code |
| `limitedNum` | number | `10` | 返回条数（1–10） |
| `showWZ` | boolean | `false` | 是否显示无座 |
| `format` | string | `text` | `text` / `json` |
| `sortFlag` | string | — | 同 get-tickets |
| `sortReverse` | boolean | `false` | 逆序 |
| `trainFilterFlags` | string | — | 同 get-tickets |
| `earliestStartTime` | number | `0` | 同 get-tickets |
| `latestStartTime` | number | `24` | 同 get-tickets |

### json 返回字段（每条方案）

| 字段 | 说明 |
|------|------|
| `start_time` / `arrive_time` | 全程起止时刻 |
| `lishi` | 全程历时 |
| `middle_station_name` | 中转站名 |
| `wait_time` | 候车/换乘等待时间 |
| `same_train` | 是否同车换乘 |
| `same_station` | 是否同站换乘 |
| `ticketList[]` | 各程详情（含 prices[]） |
| `start_train_code` | 首程车次 |

---

## get-train-route-stations

列车经停站查询。内部调用 12306 `/otn/czxx/queryByTrainNo`。

**必填**：`trainCode`, `departDate`

| 参数 | 类型 | 默认 | 说明 |
|------|------|------|------|
| `trainCode` | string | — | 车次号，如 `"G1033"` |
| `departDate` | string | — | 出发日期 `yyyy-MM-dd` |
| `format` | string | `text` | `text` / `json` |

返回：经停站名、到达时间、出发时间、停留时间。

---

## 12306 API 对应关系

| MCP 工具 | 12306 接口 |
|---------|-----------|
| 车站数据加载 | 12306 首页 JS 车站文件 |
| `get-tickets` | `/otn/leftTicket/query` |
| `get-interline-tickets` | `/lcquery/queryU` |
| `get-train-route-stations` | `/otn/czxx/queryByTrainNo` |

所有核心工具调用前均获取 12306 Cookie 用于身份验证。
