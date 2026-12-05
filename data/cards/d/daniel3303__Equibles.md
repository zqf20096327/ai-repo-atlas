# daniel3303/Equibles

⭐ 254 · C# · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**自托管金融数据 MCP 服务器，供 AI 代理查询 SEC/市场数据**

自托管、开源的金融数据 MCP 服务器：抓取并存储 SEC 文件与 XBRL 财报、13F 持仓、内部人与国会交易、FRED 经济指标、CFTC/CBOE 持仓、政府合同、欧洲上市股票及日线行情，以 70 个 MCP 工具暴露给 Claude、ChatGPT、Cursor 等 AI 代理查询。通过 Docker Compose 运行 PostgreSQL、Web 门户、MCP 服务与抓取 worker。部分数据（财报电话会转录、实时报价、期权链、LLM 提取 KPI）仅在云服务 Equibles Cloud 提供，云有每日 100 次请求的免费档。许可证为 AGPL-3.0。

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

- 70 个自托管 MCP 工具，覆盖 SEC 文件、13F、内部人/国会交易、FRED、CFTC/CBOE 等
- Docker Compose 一键启动数据库、Web 门户、MCP 服务与抓取 worker
- 覆盖美股及欧洲主要交易所上市股票，按 MIC:TICKER 查询
- 云版本提供电话会转录、实时报价、期权链等扩展工具

## 适用场景

- 让 Claude/Cursor 等 AI 代理直接查询 SEC 文件与财务数据
- 自托管一套免费的美股与欧股基本面数据库
- 查询内部人、国会交易与机构 13F 持仓变动

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L22: Everything marked **Self-hosted** is scraped, stored, and served by this repo — **70 MCP tools**, no account, no ke

## 星数曲线

```mermaid
xychart-beta
    title "daniel3303/Equibles 星数(近 13 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-21", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05"]
    y-axis "stars" 237 --> 255
    line [240, 238, 242, 244, 243, 245, 246, 247, 248, 250, 251, 252, 254]
```

2026-11-02 240 → 2026-12-05 254（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f280d9719977` · [字段定义](../../DATASET.md)*
