# daniel3303/Equibles

⭐ 260 · C# · AGPL-3.0 · 推送 2026-12-27 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**给 AI agent 提供金融数据的自托管 MCP 服务器**

自托管、开源的金融数据 MCP 服务器，抓取并存储 SEC 文件与 XBRL 财务数据、13F 机构持仓、内部人与国会交易、做空数据、FRED 经济指标、CFTC/CBOE 持仓、政府合同和日线行情，通过 74 个 MCP 工具对外提供，供 Claude、ChatGPT、Cursor 等客户端直接查询；附带 Web 浏览门户。部署走 Docker Compose，含 PostgreSQL（ParadeDB）、迁移、Web、MCP 与爬虫 worker 五类服务；FINRA 与 FRED 数据源需免费 API key，缺省时对应爬虫跳过。Equibles Cloud 在同一核心上叠加财报电话会、实时报价、期权链等付费/免费档功能。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自托管提供 74 个 MCP 工具，无需账号与 key
- 覆盖 SEC 文件/XBRL、13F、内部人与国会交易、做空数据等数据域
- Docker Compose 一键启动数据库、Web 门户、MCP 服务器与爬虫 worker
- 提供托管端点 mcp.equibles.com 免费档（100 请求/天）

## 适用场景

- 让 Claude/ChatGPT/Cursor 直接查询 SEC 财报与机构持仓
- 自托管构建个人投研数据栈并跟踪内部人交易
- 通过 MCP 协议把金融数据接入自建 agent 工作流

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L22: Everything marked **Self-hosted** is scraped, stored, and served by this repo — **74 MCP tools**, no account, no ke
> L97: |**mcp**|8081|MCP server for AI assistants|

## 星数曲线

```mermaid
xychart-beta
    title "daniel3303/Equibles 星数(近 11 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-10", "2026-12-19", "2026-12-25", "2026-12-28"]
    y-axis "stars" 247 --> 261
    line [248, 250, 251, 252, 254, 256, 257, 258, 259, 260, 260]
```

2026-11-29 248 → 2026-12-28 260（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `d132d832af6b` · [字段定义](../../DATASET.md)*
