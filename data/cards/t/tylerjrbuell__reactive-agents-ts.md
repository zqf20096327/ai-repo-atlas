# tylerjrbuell/reactive-agents-ts

⭐ 33 · TypeScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/tylerjrbuell/reactive-agents-ts) · [官网](https://docs.reactiveagents.dev) · 个人维护

**TypeScript agent 开发框架：可控制、可审计、本地/云端模型同代码运行**

基于 Effect-TS 构建的 TypeScript agent 框架，通过可控、可观测的 harness 层运行 agent。每次运行生成包含工具调用、交付物与结束原因的凭证记录（默认关闭 Ed25519 签名）；每次运行写入 trace，可用 `rax diagnose cause` 定位失败原因，12 个生命周期阶段提供 before/after/on-error 钩子；可选 durable runs 在崩溃后从检查点恢复；本地 Cortex Studio 实时查看运行与构建 agent。支持 8 家 LLM 提供商与 8 种推理策略，Bun 或 Node.js 22.5+ 运行，MIT 许可，pre-1.0 版本可能有破坏性变更。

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

- 同一份代码可在本地 Ollama 模型与 Claude/GPT/Gemini 上运行，仅需改模型一行
- 每次运行返回凭证记录（工具调用、交付物、结束判定），可选 Ed25519 签名
- trace 诊断与快照重放：rax 定位失败原因，重放时固定工具结果
- 8 家 LLM 提供商与 8 种推理策略（ReAct、Plan-Execute、Tree-of-Thought 等）

## 适用场景

- 用 TypeScript 构建工具调用型 agent 并在本地与云端模型间切换
- 对 agent 运行做凭证留痕与失败原因诊断
- 需要崩溃恢复与生产环境运行清单的 agent 部署
- 本地启动 Cortex Studio 实时调试运行与构建 agent

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L7: An open-source TypeScript framework for building agents, built on a controllable, observable harness that runs relia
> L22: - **The same code runs on a local or a hosted model.** A 4B Ollama model or Claude, GPT or Gemini: only the model l
> L31: |**8 LLM providers**|Anthropic, OpenAI, Gemini, Groq, xAI, Ollama (local), LiteLLM (40+ models), Test|

## 星数曲线

```mermaid
xychart-beta
    title "tylerjrbuell/reactive-agents-ts 星数(近 4 点)"
    x-axis ["2026-11-08", "2026-11-11", "2026-11-20", "2026-12-08"]
    y-axis "stars" 30 --> 34
    line [31, 32, 33, 33]
```

2026-11-08 31 → 2026-12-08 33（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `50e86403cd38` · [字段定义](../../DATASET.md)*
