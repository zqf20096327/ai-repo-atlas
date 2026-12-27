# daniel3303/Equibles

⭐ 260 · C# · AGPL-3.0 · 推送 2026-12-26 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**自托管金融数据 MCP 服务器：让 AI 代理查询 SEC/市场数据**

自托管的开源金融数据 MCP 服务器，抓取并存储 SEC 文件与 XBRL 财务数据、13F 持仓、内部人与国会议员交易、做空数据、FRED 经济指标、CFTC/CBOE 持仓、政府合同和日线价格，通过 Model Context Protocol 暴露为 74 个工具，供 Claude、ChatGPT、Cursor 等 AI 代理直接查询。股票范围覆盖美股及欧洲主要交易所上市证券。通过 Docker Compose 部署，含数据库、Web 门户、MCP 服务与抓取 worker 四个服务；FINRA 与 FRED 数据源需免费 API key。另提供托管版 Equibles Cloud，在相同协议与工具名之上增加财报电话会转录、实时报价、期权链等云专属工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管部分提供 74 个 MCP 工具，无需账号与 key
- 数据源覆盖 SEC EDGAR/XBRL、13F、国会议员交易、FRED、CFTC、CBOE、USAspending 等
- Docker Compose 一键启动 db/web/mcp/worker 四个服务
- 覆盖美股及 Euronext、Xetra、伦敦等欧洲交易所上市证券，支持 MIC:TICKER 格式

## 适用场景

- 让 Claude/Cursor 等 AI 助手直接查询 SEC 文件与财务数据
- 本地抓取并持有机构持仓、内部人交易等公开金融数据
- 为 AI 代理提供经济指标、期货持仓、期权等市场上下文

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L96: |**mcp**|8081|MCP server for AI assistants|

## 星数曲线

```mermaid
xychart-beta
    title "daniel3303/Equibles 星数(近 11 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-25", "2026-12-27"]
    y-axis "stars" 247 --> 261
    line [248, 250, 251, 252, 254, 256, 257, 258, 259, 260, 260]
```

2026-11-28 248 → 2026-12-27 260（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `65ceeb684a4e` · [字段定义](../../DATASET.md)*
