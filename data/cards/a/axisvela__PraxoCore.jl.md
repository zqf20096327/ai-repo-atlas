# axisvela/PraxoCore.jl

⭐ 3 · Julia · MIT · 推送 2026-12-04 · [GitHub](https://github.com/axisvela/PraxoCore.jl) · [官网](https://axisvela.github.io/praxo-core/languages/julia/) · 组织维护 · 中文 README

**给 Julia 开发者的可嵌入 AI Agent 框架**

PRAXO-CORE AI Agent 框架契约的 Julia 实现，提供工具调用解析、policy 钩子、human-in-the-loop 审批、checkpoint 与执行事件等能力，并实现工具调用解析、JSON Schema、插件清单、记忆、事件、流、检查点、路径策略、上下文预算、中间件与 agent 循环等 11 个一致性向量组。内置 OpenAI 兼容、Anthropic 与 Gemini 流式模型适配器，以及 Harmovela 与 OpenTelemetry 事件 sink、检索器接口与子 agent 委托机制。安装方式为源码 Pkg.develop，尚未发布到 Julia General 注册表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 实现 11 组一致性向量：工具调用、检查点、路径策略、中间件、agent 循环等
- 提供 OpenAI 兼容、Anthropic、Gemini 三种流式模型适配器
- 支持 human-in-the-loop：interrupt_on 暂停工具调用，approve/edit/reject/respond 四种决策
- 提供 OpenTelemetry 与 Harmovela 事件 sink 及可注入 transport 离线运行

## 适用场景

- 在 Julia 项目中嵌入带工具调用与策略控制的 agent
- 工具执行前需要人工审批或参数编辑的流程
- 将 agent 执行事件接入 OpenTelemetry 追踪或外部事件服务
- 通过可注入 transport 在无网络环境下测试适配器逻辑

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: Julia implementation of the PRAXO-CORE AI agent framework contract.
> L11: PRAXO-CORE (also written praxocore) provides an embeddable, MIT-licensed agent framework for Julia, with tool calli
> L39: path policy, context budgets, middleware, and the agent loop.

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/PraxoCore.jl 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-07"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-07 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `56584efb5740` · [字段定义](../../DATASET.md)*
