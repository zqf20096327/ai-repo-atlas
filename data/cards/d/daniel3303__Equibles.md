# daniel3303/Equibles

⭐ 258 · C# · AGPL-3.0 · 推送 2026-12-12 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**自托管金融数据 MCP 服务器：让 AI 代理查询 SEC/FRED 等数据**

开源核心通过爬取、存储并以 Model Context Protocol 暴露 74 个 MCP 工具，覆盖 SEC 文件与 XBRL 财报、13F 持仓、内部人与国会交易、做空数据、FRED 经济指标、CFTC/CBOE 持仓、政府合同、欧洲上市股票与日线价格，供 Claude、ChatGPT、Cursor 等代理直接查询。以 Docker Compose 部署，含 PostgreSQL（ParadeDB）、Web 门户、MCP 服务器与爬虫 worker 四个服务。FINRA 与 FRED 需免费 API key，缺失时对应爬虫自动跳过；价格数据需绑定 Equibles 账号。商业云版在相同协议上追加转录、实时报价等工具。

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

- 74 个自托管 MCP 工具覆盖 SEC、FRED、CFTC、CBOE 等多源数据
- 以 Model Context Protocol 提供服务，Claude/ChatGPT/Cursor 可直接接入
- Docker Compose 一键启动 4 个服务（数据库、Web、MCP、爬虫 worker）
- 商业云版走相同协议与工具名，追加转录/实时报价等云端专属数据

## 适用场景

- 让 AI 助手直接查询 SEC 文件、财报与机构持仓
- 追踪内部人交易与国会交易数据做研究
- 自托管维护美股与欧洲上市股票的数据库
- 为量化或投资研究代理提供金融数据后端

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L22: Everything marked **Self-hosted** is scraped, stored, and served by this repo — **74 MCP tools**, no account, no ke

## 星数曲线

```mermaid
xychart-beta
    title "daniel3303/Equibles 星数(近 12 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-21", "2026-11-25", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-13"]
    y-axis "stars" 244 --> 259
    line [245, 246, 247, 248, 250, 251, 252, 254, 256, 257, 258, 258]
```

2026-11-14 245 → 2026-12-13 258（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `4712fd590069` · [字段定义](../../DATASET.md)*
