# guangxiangdebizi/FinanceMCP

⭐ 888 · TypeScript · MIT · 推送 2026-12-31 · [GitHub](https://github.com/guangxiangdebizi/FinanceMCP) · 个人维护 · 中文 README

**给 AI Agent 提供多市场金融数据的 MCP 服务器**

基于 Node.js、Express 与 MCP SDK 构建的金融数据 MCP 服务器，通过 19 个稳定工具向 AI Agent 提供 A 股、港股、美股、基金、债券、宏观与加密资产行情、财报和财经新闻。关键机制：多数据源（Tushare、Qveris、恒生聚源、Binance 及多个免 Key 公开源）按优先级自动路由与降级，每次返回标注实际来源与完整路由。凭证均可选，部分公开数据免 Key。需要 Node.js 20+，公网托管 Endpoint 目前暂停，需本地 stdio 或自行部署。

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

- 19 个 MCP Tools 覆盖行情、财报、宏观与新闻查询
- 多数据源自动路由与降级，返回时标注实际来源
- 部分公开数据免 Key，开箱即用
- 内置 610 个指标与因子定义，支持自定义公式与因子检验

## 适用场景

- 让 Claude、Cursor 等 MCP 客户端直接查询多市场金融数据
- 智能投研场景中为 AI Agent 提供可追溯的数据能力
- 无需申请凭证即可查询加密行情与海外宏观数据

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L51: 在 FinNote 的整体架构中，FinanceMCP 作为核心的 **金融数据与 MCP 工具服务层**，基于 Node.js、Express 与 Model Context Protocol（MCP）SDK 构建。目前通过 1
> L59: 因此，FinanceMCP 不仅可以作为独立的金融数据 MCP Server 接入 Claude、Cursor、Codex 等 MCP Client 或 AI Agent，也可以作为 FinNote 等上层 AI 应用的金融数据基

## 星数曲线

```mermaid
xychart-beta
    title "guangxiangdebizi/FinanceMCP 星数(近 11 点)"
    x-axis ["2026-12-04", "2026-12-07", "2026-12-12", "2026-12-14", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-30", "2027-01-02"]
    y-axis "stars" 875 --> 889
    line [876, 877, 878, 879, 881, 882, 884, 885, 886, 888, 888]
```

2026-12-04 876 → 2027-01-02 888（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 mid · 依据 README sha `8f6e7be4e5d9` · [字段定义](../../DATASET.md)*
