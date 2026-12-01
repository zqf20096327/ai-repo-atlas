# axisvela/praxo-core-Julia

⭐ 3 · Julia · MIT · 推送 2026-11-29 · [GitHub](https://github.com/axisvela/praxo-core-Julia) · [官网](https://axisvela.github.io/praxo-core/languages/julia/) · 组织维护

**PRAXO-CORE AI 代理框架契约的 Julia 实现**

PRAXO-CORE AI 代理框架契约（SPEC 0.2.0）的 Julia 语言实现，实现全部十一组一致性向量：工具调用解析、JSON Schema、插件清单、内存、事件、流类型、检查点、路径策略、上下文预算、中间件与代理循环。提供 OpenAI 兼容、Anthropic、Gemini 三种流式模型适配器，OpenTelemetry 与 Harmovela 事件接收器，检索器接缝、子代理委托和人工审批（HITL）中断机制。面向需要在 Julia 中嵌入代理运行时的开发者，仅依赖 JSON.jl。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现全部十一组一致性向量（工具调用、检查点、策略、中间件、代理循环等）
- OpenAI 兼容 / Anthropic / Gemini 流式模型适配器，支持无网络 transport 注入
- 人工审批机制：approve/edit/reject/respond 四种中断决策
- OpenTelemetry OTLP/HTTP 事件接收器，无需 OTel SDK

## 适用场景

- 在 Julia 项目中嵌入带策略与检查点的 AI 代理运行时
- 为工具调用添加人工审批与参数编辑环节
- 通过 OpenTelemetry 接收器输出代理运行事件用于追踪

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Julia implementation of the PRAXO-CORE AI agent framework contract.
> L22: `0.8.0` implements all eleven conformance vector groups: tool-call parsing, JSON
> L135: `AgentOptions` accepts `interrupt_on`, `on_interrupt_decision`, and

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-Julia 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-29 3 → 2026-12-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `326ec608ea62` · [字段定义](../../DATASET.md)*
