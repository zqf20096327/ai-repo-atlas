# blixtrade/memecoin-mcp-server

⭐ 17 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/blixtrade/memecoin-mcp-server) · [官网](https://memecoinapi.com) · 组织维护

**给 AI agent 提供 memecoin 数据查询工具的 MCP 服务器**

面向 Claude、Cursor、Windsurf 等 MCP 客户端的 memecoin 数据服务器，把 pump.fun 新币发布、rug 检查、持有人、bundle、开发者历史、钱包 PnL、热门币等查询封装为 MCP 工具，后端为 memecoinapi.com 聚合 API。支持托管接入（Streamable HTTP 端点）与本地 stdio 桥接两种方式；本地包是连接托管服务的桥，工具列表由服务端下发，新增端点无需更新本地包。使用需获取 API key，MIT 许可、零依赖。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 pump.fun 发布、rug 检查、持有人、bundle、dev history、钱包 PnL、热门币等 MCP 工具
- 托管端点（Streamable HTTP）直接接入，本地以 stdio 桥接运行
- 工具列表由服务端下发，新增端点无需更新本地包
- 零依赖，MIT 许可

## 适用场景

- 在 Claude/Cursor 中询问某 pump.fun 代币是否安全
- 查询某币首批买家与开发者历史
- 获取 pump.fun 当前热门代币

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L18: Memecoin MCP server for Claude, Cursor, Windsurf and any AI agent: pump.fun launches, rug checks, holders, bundles,
> L29: The server runs at `https://api.memecoinapi.com/mcp` (Streamable HTTP). Clients that speak remote MCP can use it di
> L37: For clients that only run local servers, this package is a tiny stdio bridge to the hosted one.

## 星数曲线

```mermaid
xychart-beta
    title "blixtrade/memecoin-mcp-server 星数(近 11 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 2 --> 18
    line [3, 4, 3, 5, 6, 7, 8, 14, 16, 17, 17]
```

2026-12-16 3 → 2026-12-31 17（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `14498f8cb360` · [字段定义](../../DATASET.md)*
