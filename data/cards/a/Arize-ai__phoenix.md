# Arize-ai/phoenix

⭐ 12,743 · Python · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/Arize-ai/phoenix) · [官网](https://arize.com/docs/phoenix) · 组织维护 · 中文 README

**AI agent 的追踪、评测与改进开源平台**

Arize Phoenix 是用于追踪、评测和改进 AI agent 的开源平台。核心工作流：记录每次 agent 运行的逐步 trace（模型调用、检索、工具调用），用 LLM/代码/内置 evaluator、人工标注和用户反馈打分；将失败运行存为数据集样例，通过实验对比变更前后分数，通过后发布并持续对新流量评分。基于 OpenTelemetry 构建，与框架、语言、供应商无关；提供 Python 与 TypeScript 子包（otel/client/evals/cli），支持 pip/uvx 本地运行及 Docker/Kubernetes 团队部署，内置 MCP 服务器与应用内 agent PXI。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 逐步 trace 记录模型/检索/工具调用，含会话分组与成本累计
- 项目 evaluator 对实时流量打分，支持 LLM、代码、内置与决策 evaluator
- 数据集+实验机制对比变更前后分数，评测可写成 pytest/Vitest/Jest 测试进 CI
- 基于 OpenTelemetry，提供 Python/TypeScript SDK、MCP 服务器与 px CLI

## 适用场景

- 排查 agent 生产环境中失败的具体步骤和耗时/token去向
- 对线上 agent 流量做持续评测并收集人工标注与用户反馈
- 将生产失败 trace 沉淀为数据集，用实验验证 prompt 或版本变更
- 在 CI 中运行评测测试，防止 agent 回归

## 场景标签

`LLM 可观测性` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L21:  Phoenix is an open-source platform to trace, evaluate, and improve AI agents.
> L139: Phoenix is built on OpenTelemetry and is vendor, language, and framework agnostic. Add the OpenInference instrumen
> L143: Popular integrations include agent frameworks (OpenAI Agents SDK, Claude Agent SDK, LangGraph, Vercel AI SDK, Mast

## 星数曲线

```mermaid
xychart-beta
    title "Arize-ai/phoenix 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 12332 --> 12780
    line [12369, 12375, 12387, 12426, 12445, 12463, 12471, 12482, 12500, 12521, 12531, 12541, 12551, 12561, 12578, 12609, 12622, 12630, 12638, 12648, 12670, 12684, 12700, 12722, 12734, 12743]
```

2026-11-22 12,369 → 2026-12-21 12,743（+374）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a0f48e301888` · [字段定义](../../DATASET.md)*
