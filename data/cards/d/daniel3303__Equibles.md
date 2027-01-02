# daniel3303/Equibles

⭐ 262 · C# · AGPL-3.0 · 推送 2027-01-01 · [GitHub](https://github.com/daniel3303/Equibles) · [官网](https://equibles.com) · 个人维护

**为 AI agent 提供金融数据的自托管 MCP 服务器**

自托管的金融数据 MCP 服务器：抓取并存储 SEC 文件与 XBRL 财报、13F 机构持仓、内部人与国会交易、FINRA/SEC 空头数据、FRED 经济指标、CFTC/CBOE 持仓、政府合同及美股与欧洲交易所日行情，以 74 个 MCP 工具通过 Model Context Protocol 暴露给 Claude、ChatGPT、Cursor 等 agent 查询。Docker Compose 一键部署数据库、Web 门户、MCP 服务与爬虫；FINRA 与 FRED 数据源需各自的免费 API key。另有商业运营的 Equibles Cloud 提供电话会记录、实时报价、期权链等扩展工具，含每日 100 次请求的免费档。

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

- 自托管提供 74 个 MCP 工具，无需账号或密钥即可使用
- 覆盖 SEC 文件全文检索、XBRL 三表、13F、内部人/国会交易、FRED、CFTC/CBOE 等数据域
- Docker Compose 启动数据库、Web 门户、MCP 服务与爬虫 worker
- 另提供 Equibles Cloud 版本，新增财报电话会转录、实时报价、期权链等工具

## 适用场景

- 让 Claude/ChatGPT/Cursor 等 agent 直接查询 SEC 文件与财务数据
- 自托管一套美股及欧洲上市公司的结构化金融数据库
- 跟踪内部人交易、国会交易与机构 13F 持仓变化
- 通过 MCP 协议为投研工作流接入多源市场数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L12: **Equibles is a self-hosted, open-source financial data MCP server** — an open-source alternative to a Bloomberg Te
> L76: ## Quick Start
> L80: The fastest way to get everything running. Requires Docker.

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
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `dd5bebe71d8b` · [字段定义](../../DATASET.md)*
