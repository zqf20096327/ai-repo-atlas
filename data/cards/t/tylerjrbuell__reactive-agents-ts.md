# tylerjrbuell/reactive-agents-ts

⭐ 35 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/tylerjrbuell/reactive-agents-ts) · [官网](https://docs.reactiveagents.dev) · 个人维护

**TypeScript agent 框架：可控可审计地在本地或云端模型上运行 agent**

基于 Effect-TS 与 Bun 的开源 TypeScript agent 构建框架。核心机制包括：同一份代码切换本地模型与云端 API、每次运行产出带证据判定且可选 Ed25519 签名的运行回执（Receipt）、12 个生命周期阶段的 hook 与失败原因诊断命令、可崩溃恢复的持久化运行、默认无遥测。内置 Cortex 本地可视化 Studio 用于实时查看运行、检查 trace 与构建 agent。面向需要在本地模型与托管模型间可靠迁移、并对运行过程做审计的开发者。pre-1.0 阶段，minor 版本可能破坏兼容。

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

- 同一份代码在 4B 本地 Ollama 模型与 Claude/GPT/Gemini 间切换，仅改模型行
- 每次运行生成工具调用、交付物与结束原因的回执记录，可选 Ed25519 签名
- 12 个生命周期阶段 hook、失败原因诊断（rax diagnose）与固定工具结果的 trace 重放
- 支持 ReAct、Plan-Execute、Tree-of-Thought 等 8 种推理策略

## 适用场景

- 用 TypeScript 搭建可对接本地小模型或云端大模型的 agent 应用
- 生产环境中审计每次 agent 运行使用了什么工具、如何结束
- agent 运行失败时诊断具体原因并复现 trace
- 本地机器上实时检查 agent 运行的上下文与熵轨迹

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: An open-source TypeScript framework for building agents, built on a controllable, observable harness that runs relia
> L31: |**9 LLM providers**|Anthropic, OpenAI, Gemini, Groq, xAI, Amazon Bedrock (Claude), Ollama (local), LiteLLM (40+ mo
> L24: - **Failed runs explain themselves.** Every run writes a trace, and `rax diagnose cause <runId>` names why it faile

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `d2a04f7c62ec` · [字段定义](../../DATASET.md)*
