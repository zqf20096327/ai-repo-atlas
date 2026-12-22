# openaudr/audr

⭐ 21 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/openaudr/audr) · [官网](https://openaudr.dev/) · 组织维护

**为 agent 运行归因与计量的开放 JSON 记录标准**

AUDR 定义了一种开放 JSON 记录格式：每个被计量的 agent 操作生成一条记录，携带发起者身份与用量归因，使应用层、路由层、provider 层各自产生的记录可通过 run_id/span_id 去重合并。仓库提供 JSON Schema 校验、一致性测试 fixture、Python/TypeScript 核心 SDK、多种运行时适配器，以及向 Chargebee、Lago、OpenMeter、Stigg 等计费系统交付记录的 sink。记录不包含 prompt 内容、密钥与 PII。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每操作一条 JSON 记录，按 (run_id, span_id) 跨组件合并与去重
- Python 与 TypeScript 核心 SDK，适配 langfuse/litellm/openrouter/vercel-ai/mastra 等运行时
- sink 生态对接 Chargebee、Lago、OpenMeter、Stigg 等计费/计量目标
- JSON Schema Draft 2020-12 校验与语言中立的一致性 fixture

## 适用场景

- 统计上个月每个客户的 agent 运行成本
- 把模型 token 用量按客户与功能归因并推送计费系统
- 为 agent 平台建立跨层的用量审计与对账记录

## 场景标签

 · 领域:LLM 基础设施/计量计费标准

## 证据(README 行号)

> L11: An open standard for recording who initiated an agent run and what each step
> L73: Three parts work together. An **adapter** observes an agent runtime and builds a record per
> L101: the ecosystem. Granular cost and usage instrumentation are foundational to agent

## 星数曲线

```mermaid
xychart-beta
    title "openaudr/audr 星数(近 6 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-12-03", "2026-12-06", "2026-12-10", "2026-12-22"]
    y-axis "stars" 16 --> 22
    line [17, 18, 19, 20, 21, 21]
```

2026-11-23 17 → 2026-12-22 21（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `ec123d38ebdd` · [字段定义](../../DATASET.md)*
