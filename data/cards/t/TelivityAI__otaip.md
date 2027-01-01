# TelivityAI/otaip

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/TelivityAI/otaip) · [官网](https://telivity.app) · 组织维护

**为旅游业构建 AI agent 订票编排的平台：77 个带管线的 agent**

面向旅游业的开源 AI agent 编排平台，将机票与酒店订票全生命周期（搜索、定价、订座、出票、改签、退款、BSP/ARC 结算）建模为 77 个类型化 agent，覆盖 12 个业务阶段；通过 27 个分销适配器接入 Amadeus、Sabre、Duffel、Hotelbeds 等 GDS/NDC/酒店渠道。LLM 编排的调用须经过六道管线门（schema 校验、意图锁定、置信度门控等），并提供幻觉基准评测工具。TypeScript 编写，pnpm 安装，Mock 适配器可零 API key 演示。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 77 个带 AgentContract 的类型化 agent，覆盖 12 个订票业务阶段
- 27 个分销适配器，含 GDS、NDC、LCC、bedbank、PMS 等渠道
- 六门管线校验系统拦截 LLM 幻觉（伪造 Offer ID、意图漂移等）
- 内置确定性幻觉评测工具 @otaip/evals 与 CLI

## 适用场景

- 搭建 OTA 平台，跨多供应商搜索、订票、出票并自动切换渠道
- 航空公司构建 NDC + GDS 分销路由层
- 开发带工具校验的旅行 AI 助手
- 构建 TMC 中台自动化与企业差旅合规管控

## 场景标签

`Agent 框架` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L3: The full airline and hotel booking lifecycle — search, pricing, booking, ticketing, exchange, refund, and BSP/ARC se
> L5: **77 agents. 27 distribution adapters. 77 pipeline-contracted agents. TypeScript strict.** See PRODUCTION_DOD.md for
> L123: The pipeline validator enforces six gates on every LLM-orchestrated call: schema conformance, semantic validation,

## 星数曲线

```mermaid
xychart-beta
    title "TelivityAI/otaip 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-18", "2027-01-01"]
    y-axis "stars" 47 --> 51
    line [48, 49, 50, 50]
```

2026-12-03 48 → 2027-01-01 50（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `5eec12738b23` · [字段定义](../../DATASET.md)*
