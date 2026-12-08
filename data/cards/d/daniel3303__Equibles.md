# daniel3303/Equibles

⭐ 257 · C# · AGPL-3.0 · 推送 2026-12-06 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**自托管金融数据 MCP 服务器：供 AI 代理查询 SEC/市场数据**

自托管的开源金融数据 MCP 服务器，抓取并存储 SEC 文件与 XBRL 财报、13F 持仓、内部人与国会交易、空头数据、FRED 经济指标、CFTC/CBOE 持仓、政府合同与日线价格，以 70 个 MCP 工具形式供 Claude、ChatGPT、Cursor 等 AI 代理直接查询，股票范围覆盖美股及欧洲主要交易所。通过 Docker Compose 运行数据库、Web 门户、MCP 服务与抓取 worker 四个服务；FINRA 与 FRED 抓取器需免费 API key，缺失时跳过不阻塞。Equibles Cloud 托管同一核心并追加财报电话会转录、实时行情、期权链等云专属工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 70 个自托管 MCP 工具，无需账号与 API key
- 数据源覆盖 SEC EDGAR/XBRL、13F、FRED、CFTC、CBOE、USAspending 等
- Docker Compose 一键启动抓取、存储、Web 门户与 MCP 服务
- 支持美股与欧洲主要交易所上市证券（MIC:TICKER 格式）

## 适用场景

- 让 Claude 或 Cursor 直接查询 SEC 财报与机构持仓
- 自托管搭建个人金融数据库并跟踪内部人与国会交易
- 以 MCP 工具形式为 AI 代理提供经济指标与市场数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L96: |**mcp**|8081|MCP server for AI assistants|

## 星数曲线

```mermaid
xychart-beta
    title "daniel3303/Equibles 星数(近 14 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-21", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 241 --> 258
    line [242, 244, 243, 245, 246, 247, 248, 250, 251, 252, 254, 256, 257, 257]
```

2026-11-08 242 → 2026-12-08 257（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `f3e736dabf8a` · [字段定义](../../DATASET.md)*
