# tylerjrbuell/reactive-agents-ts

⭐ 35 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tylerjrbuell/reactive-agents-ts) · [官网](https://docs.reactiveagents.dev) · 个人维护

**TypeScript agent 框架：可审计、可控制地构建 agent**

开源 TypeScript agent 框架，基于 Effect-TS 构建，提供可控、可观测的运行框架。同一代码可在本地模型（Ollama）与托管 API（Anthropic/OpenAI/Gemini 等 9 家 provider）之间切换，只改模型一行。每次运行生成包含工具调用与交付物的运行回执，可 Ed25519 签名；每次运行写 trace，失败可用 rax CLI 诊断原因；支持 12 个生命周期阶段钩子、trace 回放、可选的崩溃恢复（checkpoint）。Cortex 为本地 studio 用于实时查看运行与检查 trace。安装依赖 Bun 或 Node.js 22.5+，pre-1.0 阶段，小版本可能存在破坏性变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 9 家 LLM provider 支持，含 Ollama 本地模型与 LiteLLM 桥接
- 每次运行生成回执（receipt），可选 Ed25519 签名
- trace 诊断与回放：rax diagnose 定位失败原因，12 个生命周期钩子
- Cortex 本地 studio 实时查看与调试运行

## 适用场景

- 同一 agent 代码在本地小模型与云端前沿模型间切换运行
- 需要每次运行留有可审计证据链的 agent 应用
- agent 生产运行中需要崩溃恢复与失败根因诊断

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: An open-source TypeScript framework for building agents, built on a controllable, observable harness that runs relia
> L31: |**9 LLM providers**|Anthropic, OpenAI, Gemini, Groq, xAI, Amazon Bedrock (Claude), Ollama (local), LiteLLM (40+ mo

## 星数曲线

```mermaid
xychart-beta
    title "tylerjrbuell/reactive-agents-ts 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-20", "2026-12-23"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-24 33 → 2026-12-23 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `755fc35baf82` · [字段定义](../../DATASET.md)*
