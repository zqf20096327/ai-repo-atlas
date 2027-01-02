# daniel3303/Equibles

⭐ 262 · C# · AGPL-3.0 · 推送 2026-12-31 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**自托管金融数据 MCP 服务器：让 AI agent 查询 SEC/市场数据**

自托管的开源金融数据 MCP 服务器，抓取并存储 SEC 文件与 XBRL 财报、13F 机构持仓、内部人与国会交易、做空数据、FRED 经济指标、CFTC/CBOE 持仓、政府合同及日线价格，通过 74 个 MCP 工具向 Claude、ChatGPT、Cursor 等 agent 提供查询。股票覆盖美国上市及欧洲主要交易所。Docker Compose 一键启动数据库、Web 门户、MCP 服务器与抓取 worker；FINRA 与 FRED 数据源需各自免费 API key，缺失时对应抓取器跳过。AGPL-3.0 许可，另有 Equibles Cloud 托管版叠加财报转录、实时报价等工具。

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

- 自托管提供 74 个 MCP 工具，覆盖 SEC 文件、XBRL 财报、13F、内部人/国会交易等
- Docker Compose 启动数据库、Web 门户、MCP 服务器与抓取 worker
- 支持美国及欧洲主要交易所上市证券，按 MIC:TICKER 查询
- Equibles Cloud 叠加财报转录、实时报价、期权链等云端工具

## 适用场景

- 让 Claude/Cursor 等 AI 助手直接查询 SEC 文件与机构持仓数据
- 本地跟踪内部人交易与国会交易披露
- 自建金融数据栈并经 MCP 协议接入自研 agent

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L97: |**mcp**|8081|MCP server for AI assistants|
> L22: Everything marked **Self-hosted** is stored and served by this repo — **74 MCP tools**, no account or key to use th

## 星数曲线

```mermaid
xychart-beta
    title "daniel3303/Equibles 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-25", "2026-12-30", "2027-01-01", "2027-01-02"]
    y-axis "stars" 251 --> 263
    line [252, 254, 256, 257, 258, 259, 260, 261, 262, 262]
```

2026-12-04 252 → 2027-01-02 262（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `47070dbee055` · [字段定义](../../DATASET.md)*
