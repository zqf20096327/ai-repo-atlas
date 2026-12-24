# guangxiangdebizi/FinanceMCP

⭐ 886 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/guangxiangdebizi/FinanceMCP) · 个人维护 · 中文 README

**为 AI Agent 提供多市场金融数据的 MCP Server**

基于 Node.js、Express 与 MCP SDK 构建的金融数据 MCP Server，提供 19 个稳定工具，覆盖 A 股、港股、美股、指数、基金、债券、期货、外汇、宏观经济、财经新闻与加密资产。内置数据源路由机制：按请求携带的凭证选择 Tushare、Qveris、Twingly、恒生聚源、Binance 等来源，首选来源失败时自动降级，返回结果标注实际数据来源。支持 stdio 与 Streamable HTTP 双接入方式，另有 9 个免 Key 公开数据源开箱即用。公网托管 Endpoint 目前暂停，需本地运行或自行部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 19 个稳定 MCP 工具覆盖股票、基金、债券、宏观与加密资产
- 多数据源智能路由与自动降级，返回标注实际来源
- 9 个免 Key 公开数据源（Polymarket、SEC EDGAR、世界银行等）
- stdio 与 Streamable HTTP 双传输模式

## 适用场景

- 让 Claude、Cursor 等 MCP 客户端查询 A 股、港股、美股行情与财报
- 在投研 Agent 中调用宏观经济指标与财经新闻数据
- 通过免 Key 公开源查询加密行情、美债与政策利率

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L44: 在 FinNote 的整体架构中，FinanceMCP 作为核心的 **金融数据与 MCP 工具服务层**，基于 Node.js、Express 与 Model Context Protocol（MCP）SDK 构建。目前通过 1
> L52: 因此，FinanceMCP 不仅可以作为独立的金融数据 MCP Server 接入 Claude、Cursor、Codex 等 MCP Client 或 AI Agent，也可以作为 FinNote 等上层 AI 应用的金融数据基

## 星数曲线

```mermaid
xychart-beta
    title "guangxiangdebizi/FinanceMCP 星数(近 12 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-03", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 873 --> 887
    line [874, 875, 876, 877, 878, 879, 881, 882, 884, 885, 886, 886]
```

2026-11-25 874 → 2026-12-24 886（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `cefbfbc15e53` · [字段定义](../../DATASET.md)*
