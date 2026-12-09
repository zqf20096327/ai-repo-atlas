# axisvela/praxo-core-erlang

⭐ 4 · Erlang · MIT · 推送 2026-12-08 · [GitHub](https://github.com/axisvela/praxo-core-erlang) · [官网](https://axisvela.github.io/praxo-core/languages/erlang/) · 组织维护

**面向开发者的可嵌入 Erlang AI agent 框架**

PRAXO-CORE 的 Erlang 实现，以 Hex 包发布的可嵌入 agent 框架（MIT 许可），包含 agent 循环、内存存储、checkpoint 允许列表、路径策略、上下文压缩、事件 sink、中间件、工具选择与人工审批（human-in-the-loop）中断决策。原生提供 OpenAI 兼容、Anthropic、Gemini 三种模型接入及 MCP 客户端，附带示例、场景教程与参考应用；本仓库为发现镜像，源代码以 monorepo 为准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 内建 agent 循环、checkpoint 允许列表、路径策略与 human-in-the-loop 审批决策
- 原生支持 OpenAI 兼容端点、Anthropic、Gemini 的 SSE 流式模型接入
- 内建 MCP 客户端（stdio 与 Streamable HTTP）
- 提供 15 个示例、场景教程与参考应用（escript 运行）

## 适用场景

- 在 Erlang/OTP 应用中嵌入带策略管控的 agent 循环
- 构建需要人工审批写操作的工具调用流程
- 接入 OpenAI 兼容端点并限制工具调用范围做受限演示

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L3: PRAXO-CORE (also written praxocore) is an embeddable, MIT-licensed agent framework. PRAXO-CORE is an embeddable, MIT
> L47: |OpenAI-compatible model|native|`praxo_openai_compatible`; `streaming_model/1` and `generate_stream/3` reassemble S
> L66: |hitl|This example demonstrates a write tool that requires human approval:|

## 星数曲线

```mermaid
xychart-beta
    title "axisvela/praxo-core-erlang 星数(近 2 点)"
    x-axis ["2026-11-29", "2026-12-09"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-11-29 4 → 2026-12-09 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `dcf87f60d2f2` · [字段定义](../../DATASET.md)*
