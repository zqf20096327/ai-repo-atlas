# guangxiangdebizi/FinanceMCP

⭐ 886 · TypeScript · MIT · 推送 2026-12-23 · [GitHub](https://github.com/guangxiangdebizi/FinanceMCP) · 个人维护 · 中文 README

**为 AI Agent 提供多市场金融数据的 MCP Server**

基于 Node.js、Express 与 MCP SDK 构建的金融数据 MCP Server，提供 19 个稳定工具，覆盖股票、基金、债券、宏观指标、财经新闻、技术指标与加密资产行情。数据经 Tushare、Qveris、Twingly、恒生聚源、Binance 公开接口等多个上游路由，支持请求级优先级调整、失败自动降级与来源标注；部分免 Key 公开数据源无需凭证即可使用。支持 stdio 与 Streamable HTTP 两种接入方式，可用 npm 直接运行或 Dockerfile 自行部署；公网托管 Endpoint 目前暂停。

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

- 19 个 MCP Tools，多市场金融数据（A 股/港股/美股/基金/债券/宏观/加密资产）
- 多数据源路由与自动降级，返回标注实际数据来源
- 免 Key 公开数据（Polymarket、SEC EDGAR、美债、世界银行等）开箱即用
- 支持 stdio 与 Streamable HTTP 双传输模式，按凭证动态裁剪工具目录

## 适用场景

- 把实时行情、财报、宏观指标接入 Claude/Cursor 等 MCP 客户端做投研分析
- 查询财经新闻与 7×24 热点用于市场监控
- 无需 API Key 快速使用加密行情与美股公告等公开数据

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `8af930bd937d` · [字段定义](../../DATASET.md)*
