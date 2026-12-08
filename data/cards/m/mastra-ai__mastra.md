# mastra-ai/mastra

⭐ 30,046 · TypeScript · NOASSERTION · 推送 2026-12-06 · [GitHub](https://github.com/mastra-ai/mastra) · [官网](https://mastra.ai) · 组织维护

**构建 AI 应用与 Agent 的 TypeScript 框架**

Mastra 是面向 TypeScript 技术栈的 AI 应用与 Agent 构建框架，提供模型路由（单一接口接入 40+ 供应商）、Agent、基于图的工作流引擎、human-in-the-loop 暂停恢复、上下文与记忆管理、MCP server 编写，以及内置评测与可观测性。可与 React、Next.js、Node.js 集成或作为独立服务器部署。核心代码采用 Apache-2.0，`ee/` 目录下的企业功能在生产环境使用需企业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.6 天,年发版 97,467 位贡献者
- 涨星:近 1 天 **+22**(自 20261016 起算)
- 安装:npm 包 `bgproc` 月下载 13,832
- 平台:— · 协议:MCP

## 能力要点

- 模型路由：一个标准接口接入 OpenAI、Anthropic、Gemini 等 40+ 供应商
- 图工作流引擎支持 .then()/.branch()/.parallel() 控制流
- human-in-the-loop：暂停 Agent/工作流并基于存储恢复执行状态
- 内置 evals 与可观测性；支持编写 MCP server

## 适用场景

- 在 React/Next.js/Node 应用中集成 Agent 与工作流
- 编排需要显式控制流的多步骤流程
- 为支持 MCP 的系统暴露 Agent 与工具
- 对 Agent 做评测与生产可观测性监控

## 场景标签

`Agent 框架` `模型网关` `模型评测` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L11: Mastra is a framework for building AI-powered applications and agents with a modern TypeScript stack.
> L21: - **Model routing**: Connect to 40+ providers through one standard interface. Use models from OpenAI, Anthropic, Ge
> L25: - **Workflows**: When you need explicit control over execution, use Mastra's graph-based workflow engine to orchest

## 星数曲线

```mermaid
xychart-beta
    title "mastra-ai/mastra 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 29348 --> 30109
    line [29411, 29454, 29476, 29488, 29509, 29521, 29533, 29552, 29570, 29608, 29664, 29702, 29724, 29740, 29771, 29817, 29841, 29863, 29876, 29898, 29929, 29964, 29992, 30013, 30026, 30046, 30046]
```

2026-11-08 29,411 → 2026-12-08 30,046（+635）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `f8d95e7d3f97` · [字段定义](../../DATASET.md)*
