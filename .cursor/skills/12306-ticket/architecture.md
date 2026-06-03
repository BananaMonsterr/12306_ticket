# 12306-mcp 服务架构

整理自 [12306-mcp/docs/architecture.md](https://github.com/Joooook/12306-mcp/blob/main/docs/architecture.md) 与 [principle.md](https://github.com/Joooook/12306-mcp/blob/main/docs/principle.md)。

## 整体架构

```mermaid
graph TB
    subgraph 用户层
        User[用户]
        LLM[大语言模型 / Cursor Agent]
    end

    subgraph MCP服务层
        McpServer[12306-mcp Server]

        subgraph 基础工具层
            GetDate[get-current-date]
            GetCityStations[get-stations-code-in-city]
            GetCityCodes[get-station-code-of-citys]
            GetStationNames[get-station-code-by-names]
            GetStationInfo[get-station-by-telecode]
        end

        subgraph 核心工具层
            GetTickets[get-tickets]
            GetInterline[get-interline-tickets]
            GetRoute[get-train-route-stations]
        end
    end

    subgraph 数据层
        Stations[STATIONS]
        CityStationsMap[CITY_STATIONS]
        CityCodes[CITY_CODES]
        NameStations[NAME_STATIONS]
    end

    subgraph 外部服务
        Api12306[12306 官方 API]
    end

    User --> LLM
    LLM <--> McpServer

    GetCityStations --> CityStationsMap
    GetCityCodes --> CityCodes
    GetStationNames --> NameStations
    GetStationInfo --> Stations

    GetTickets --> Api12306
    GetInterline --> Api12306
    GetRoute --> Api12306
```

## 数据流程

### 直达查票

```
用户: "后天北京到上海的高铁"
  ↓
1. get-current-date() → "2026-06-03"
2. Agent 计算后天 → "2026-06-05"
3. get-station-code-of-citys("北京|上海")
   → 北京=BJP, 上海=SHH
4. get-tickets(date, from=BJP, to=SHH, trainFilterFlags="G")
   → Cookie 获取 → API 调用 → 格式化
5. 返回车次、时间、价格、余票
```

### 指定中转站

```
用户: "深圳到拉萨，经过西安中转"
  ↓
1. get-station-code-of-citys("深圳|拉萨")
2. get-station-code-by-names("西安") → XAY
3. get-interline-tickets(from=SZQ, to=LSO, middleStation=XAY)
4. 返回第一程 + 第二程方案
```

### 经停站

```
用户: "G7713 经停哪些站"
  ↓
1. get-current-date() → 确定日期
2. get-train-route-stations(trainCode="G7713", departDate=日期)
3. 返回经停站列表
```

## 工具依赖关系

```
get-current-date ─────────────────┐
get-station-code-by-names ────────┼──→ get-tickets
get-station-code-of-citys ────────┤
                                  ├──→ get-interline-tickets
                                  └──→ get-train-route-stations

get-stations-code-in-city ──→ 辅助选站（不直接参与查票）
get-station-by-telecode   ──→ 调试验证
get-tickets 结果          ──→ 可提取 trainCode 供经停站查询
```

## MCP 部署方式

| 方式 | 命令 / 配置 |
|------|-----------|
| npx stdio（推荐） | `npx -y 12306-mcp` |
| HTTP 模式 | `npx -y 12306-mcp --port 8080` |
| Docker stdio | `docker run --rm -it 12306-mcp npx 12306-mcp` |
| Docker HTTP | `docker run -p 8080:8080 -d 12306-mcp npx 12306-mcp --port 8080` |

Cursor 配置示例见仓库根目录 `.cursor/mcp.json.example`。
