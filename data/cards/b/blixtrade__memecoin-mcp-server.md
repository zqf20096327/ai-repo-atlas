# blixtrade/memecoin-mcp-server

⭐ 16 · JavaScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/blixtrade/memecoin-mcp-server) · [官网](https://memecoinapi.com) · 组织维护

**为 AI agent 提供 memecoin 数据工具的 MCP server**

基于 memecoinapi.com 的 MCP 服务器，把 pump.fun 新币发射、rug 检查、持有人、捆绑交易、开发者历史、钱包 PnL、热门币等数据封装为 MCP 工具，供 Claude、Cursor、Windsurf 等 agent 客户端调用。提供托管端点（Streamable HTTP，无需安装，需 API key）和本地 stdio 桥接包（npx 运行，转发到托管服务）两种接入方式。工具列表来自服务端，新增端点无需更新本地包。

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

- 将 memecoin 数据封装为 MCP 工具（rug 检查、持有人、钱包 PnL、热门币等）
- 托管端点 api.memecoinapi.com/mcp 直接可用，支持 Streamable HTTP
- 本地 stdio 桥接包，兼容仅支持本地服务器的客户端
- 工具列表由服务端下发，新增端点无需更新本地包

## 适用场景

- 让 Claude 分析某个 pump.fun 代币是否安全
- 查询某币的首批买家与捆绑交易情况
- 跟踪钱包 PnL 与 pump.fun 热门币动态

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L3: Memecoin MCP server for Claude, Cursor, Windsurf and any AI agent: pump.fun launches, rug checks, holders, bundles, 
> L12: The server runs at `https://api.memecoinapi.com/mcp` (Streamable HTTP). Clients that speak remote MCP can use it di

## 星数曲线

```mermaid
xychart-beta
    title "blixtrade/memecoin-mcp-server 星数(近 9 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-21", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28"]
    y-axis "stars" 2 --> 17
    line [3, 4, 3, 5, 6, 7, 8, 14, 16]
```

2026-12-16 3 → 2026-12-28 16（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e7938048c507` · [字段定义](../../DATASET.md)*
