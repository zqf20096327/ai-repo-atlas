# daniel3303/Equibles

⭐ 260 · C# · AGPL-3.0 · 推送 2026-12-25 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**自托管的金融数据 MCP 服务器，供 AI agent 查询**

自托管的开源金融数据 MCP 服务器：抓取并存储 SEC 文件与 XBRL 财报、13F 机构持仓、内部人与国会交易、做空数据、FRED 经济指标、CFTC/CBOE 持仓、政府合同及每日股价，通过 Model Context Protocol 以 74 个工具暴露，供 Claude、ChatGPT、Cursor 等 agent 直接查询。股票覆盖美股及欧洲主要交易所。Docker Compose 一键运行，核心版 AGPL-3.0 永久免费；Equibles Cloud 在同一核心之上增加财报电话会、实时报价、期权链等工具，免费层每天 100 次请求。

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

- 74 个 MCP 工具覆盖 SEC 文件、XBRL 财报、13F、内部人/国会交易等数据域
- Docker Compose 启动 db/web/mcp/worker 四个服务，抓取自动开始
- 通过 Model Context Protocol 供任意 AI agent 直接查询
- 开源核心 AGPL-3.0，Cloud 免费层 100 请求/天

## 适用场景

- 让 AI 助手查询 SEC 文件与财务报表数据
- 自托管整套金融数据管道供 agent 调用
- 追踪内部人交易与国会交易数据
- 查询欧洲交易所上市股票的财务与价格数据

## 场景标签

`金融量化` `网页抓取` · 领域:效率与自动化

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L96: |**mcp**|8081|MCP server for AI assistants|
> L22: Everything marked **Self-hosted** is scraped, stored, and served by this repo — **74 MCP tools**, no account, no ke

## 星数曲线

```mermaid
xychart-beta
    title "daniel3303/Equibles 星数(近 11 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 247 --> 261
    line [248, 250, 251, 252, 254, 256, 257, 258, 259, 260, 260]
```

2026-11-27 248 → 2026-12-26 260（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ad16ed48e445` · [字段定义](../../DATASET.md)*
