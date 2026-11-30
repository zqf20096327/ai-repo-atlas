# caudena/beam_weaver

⭐ 65 · Elixir · Apache-2.0 · 推送 2026-11-19 · [GitHub](https://github.com/caudena/beam_weaver) · [官网](https://docs.weavescope.com/beamweaver) · 组织维护

**Elixir 开发者构建可追踪 LLM agent 与持久工作流的框架**

BeamWeaver 是一个 Elixir 原生的 agent 与工作流框架：声明式定义 agent、将应用操作暴露为带类型的工具、通过 graph DSL 编排步骤/分支/并行工作，并提供流式输出、短期/长期记忆、人工审批、检查点持久化与中间件策略。自带 WeaveScope 追踪，按 trace 树展示每次运行的输入、输出、时延与 token/成本。依赖以 Hex 包发布，文档面向 1.0.0 版本，最小依赖设计。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 声明式 agent 定义与带类型工具、结构化输出
- graph DSL 编排步骤、分支与并行，支持检查点与持久执行
- WeaveScope 追踪：trace 树/瀑布图、p95 时延、token 与成本统计
- Fake models 与 replay transport 支持确定性测试

## 适用场景

- 在 Elixir 应用中构建客服 agent 与业务工作流
- 需要人工审批环节的 agent 流程
- 排查 agent 运行中卡住的工具调用与成本来源

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L5: Build AI agents and durable workflows inside your Elixir application.
> L61: OpenAI, Anthropic, Google Gemini, xAI, DeepSeek, Moonshot, Z.ai and TypeSafe.

## 星数曲线

```mermaid
xychart-beta
    title "caudena/beam_weaver 星数(近 3 点)"
    x-axis ["2026-10-28", "2026-11-15", "2026-11-30"]
    y-axis "stars" 63 --> 66
    line [64, 65, 65]
```

2026-10-28 64 → 2026-11-30 65（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `82ba9cc9645e` · [字段定义](../../DATASET.md)*
