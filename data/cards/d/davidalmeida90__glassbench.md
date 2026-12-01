# davidalmeida90/glassbench

⭐ 48 · HTML · Apache-2.0 · 推送 2026-10-28 · [GitHub](https://github.com/davidalmeida90/glassbench) · [官网](https://davidariasfinance.com/glassbench/) · 个人维护

**连接并基准评测金融 agent 系统的开源平台，附模拟交易**

Glassbench 将金融 agent 系统（官方 TradingAgents、AI Hedge Fund、Vibe-Trading 及自建系统，经适配器接入且不修改引擎）接到同一平台，在同一股票与日期上运行并记录每个 agent 的读取、推理与决策。提供逐 agent 实时/回放前端、SQLite 运行数据库（含 token、成本、工具调用等字段，可筛选导出 CSV）、模型与框架基准、周度回测网格，以及将结果转为 Interactive Brokers 模拟账户 bracket order 的连接。README 明确其为研究与教育工具，订单只发往模拟账户，不构成投资建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个金融 agent 引擎经单一适配器原样接入，可观测每个 LLM 调用与工具调用
- SQLite 记录每次运行并附带作者 117 次运行数据库，支持全文搜索与 CSV 导出
- 支持任意 provider 与模型 id，可并排对比同股同日的两个模型/框架及其成本
- 回测对照 buy-and-hold、均线规则与打乱评级安慰剂

## 适用场景

- 在同一股票与日期上对比不同金融 agent 框架的决策方法
- 记录并回放 agent 运行的完整推理与工具调用轨迹
- 将完成的运行转为 Interactive Brokers 模拟账户订单
- 用本地模型零 API 成本运行金融 agent 并与商业模型对比

## 场景标签

`金融量化` `模型评测` `LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L1: Glassbench: connect and benchmark finance agent systems in one platform, then trade on them. Frameworks TradingAgent
> L15: Glassbench connects finance agent systems to one platform, runs them on the same stock and date, and records what t

## 星数曲线

```mermaid
xychart-beta
    title "davidalmeida90/glassbench 星数(近 16 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-26", "2026-12-01"]
    y-axis "stars" 15 --> 51
    line [21, 22, 23, 18, 30, 33, 35, 38, 41, 42, 44, 45, 46, 47, 48, 48]
```

2026-10-29 21 → 2026-12-01 48（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `8ffe8d9f5f12` · [字段定义](../../DATASET.md)*
