# daniel3303/Equibles

⭐ 254 · C# · AGPL-3.0 · 推送 2026-12-04 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**自托管金融数据 MCP 服务器：让 AI agent 查询 SEC/FRED 等数据**

自托管开源金融数据 MCP 服务器：抓取并存储 SEC 文件与 XBRL 财报、13F 持仓、内部人与国会议员交易、FRED 经济指标、CFTC/CBOE 头寸、欧洲上市证券及日线价格，通过 Model Context Protocol 暴露约 70 个工具，供 Claude、ChatGPT、Cursor 等 agent 直接查询。Docker Compose 启动 PostgreSQL（ParadeDB）、Web 门户、MCP 服务与爬虫 worker；FINRA 与 FRED 需免费 API key，缺失时对应爬虫跳过。另提供托管版 Equibles Cloud，在相同核心上增加电话会转录、实时报价、期权链等工具（免费层 100 次/天）。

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

- 自托管核心提供约 70 个 MCP 工具，无需账号与 key
- Docker Compose 一键启动 db/web/mcp/worker 四个服务
- 数据覆盖 SEC 文件、XBRL 财报、13F、内部人与国会交易、FRED、CFTC/CBOE、欧洲上市证券
- 可选启用向量嵌入（Embedding__Enabled）

## 适用场景

- 让 Claude/Cursor 等 agent 直接查询 SEC 文件与财务数据
- 本地自建金融数据库并浏览（Web 门户 8080 端口）
- 研究内部人、机构与国会议员的交易动向
- 按 ticker 白名单筛选同步范围以控制数据量

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L22: Everything marked **Self-hosted** is scraped, stored, and served by this repo — **70 MCP tools**, no account, no ke
> L94: |**db**|5432|ParadeDB (PostgreSQL + pgvector + pg_search)|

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `c8a6348eb791` · [字段定义](../../DATASET.md)*
