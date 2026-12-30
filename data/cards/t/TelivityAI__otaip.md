# TelivityAI/otaip

⭐ 50 · TypeScript · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/TelivityAI/otaip) · [官网](https://telivity.app) · 组织维护

**旅行行业的 AI agent 编排平台：预订全流程拆成类型化 agent**

OTAIP 将机票与酒店预订的完整生命周期（搜索、定价、订座、出票、改签、退款、BSP/ARC 结算）建模为 77 个带流水线契约的类型化 agent，配套 7 个分发适配器（Amadeus/Sabre/Navitaire/Duffel/Hotelbeds 等）。核心机制是六道校验门（schema、语义、意图锁、一致性、置信度、动作分类）约束 LLM 编排调用，防止幻觉报价 ID 或未授权出票；agent 本身无需 LLM 即可运行。TypeScript 编写，以 pnpm monorepo 的 20 个 npm 包发布，另有幻觉对比基准评测包。面向开发者与企业构建 OTA、TMC 中台或航司分发层。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 77 个类型化 agent 覆盖 12 个运营阶段，全部声明流水线契约
- 六道校验门的流水线验证器约束 LLM 编排调用
- 7 个真实供应商 HTTP 适配器，含限流、熔断与安全重试
- 确定性幻觉基准：18 个对抗样例对比原始工具调用

## 适用场景

- 构建多供应商 OTA，自动渠道回退搜索与出票
- 搭建 TMC 中台，执行企业差旅政策与照管
- 开发带工具调用的旅行 AI 助手并接入供应商渠道
- 审计 agent 编排的路由与性能

## 场景标签

`模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L23: - **A travel AI assistant** — AgentLoop + pipeline validator + MCP/OpenAPI tool generation
> L82: 77 agents across 12 operational stages. Every agent implements `Agent<TInput, TOutput>` — typed inputs, typed outpu
> L103: The pipeline validator enforces six gates on every LLM-orchestrated call: schema conformance, semantic validation,

## 星数曲线

```mermaid
xychart-beta
    title "TelivityAI/otaip 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-03", "2026-12-15", "2026-12-18", "2026-12-30"]
    y-axis "stars" 46 --> 51
    line [47, 48, 49, 50, 50]
```

2026-12-01 47 → 2026-12-30 50（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `1aa55d274dfb` · [字段定义](../../DATASET.md)*
