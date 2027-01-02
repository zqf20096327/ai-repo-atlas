# Jovancoding/Network-AI

⭐ 96 · TypeScript · MIT · 推送 2027-01-01 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**为多 agent 系统提供共享状态、护栏与预算的 TypeScript 编排器**

TypeScript/Node.js 多 agent 编排器，以原子 blackboard（propose→validate→commit）协调并行 agent 的共享状态，提供 FSM 治理、按 agent 的 token 预算、HMAC/Ed25519+ML-DSA-65 审计链路、模型拒绝/回退/计费链的 GovernedModelGateway，以及可选的 ASI Strict Mode（证明携带操作、BFT 共识、终止开关）与 Perpetual Runtime。提供 33 个框架适配器，可用作库、MCP server、CLI、Claude Code 插件、Gemini CLI 扩展或 OpenClaw skill。需 Node.js 20.19+；README 说明它拦截误操作而非沙箱。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 原子 blackboard 共享状态：propose→validate→commit 防止并行 agent 写冲突
- 33 个框架适配器（LangChain、AutoGen、CrewAI、MCP、OpenAI Agents SDK 等）
- GovernedModelGateway 处理模型拒绝→回退→计费链并统一预算与审计
- 可选 ASI Strict Mode：ProofGate、BFT 共识、终止开关等控制

## 适用场景

- 多个并行 agent 修改共享状态时避免静默覆盖与脑裂
- 为 agent 项目加操作护栏、预算上限与本地审计日志
- 统一治理各 agent 对模型的调用（拒绝检测、回退路由、计费）

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L40: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L45: - **33 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe
> L57: - A **TypeScript/Node.js library** — `import { createSwarmOrchestrator } from 'network-ai'`

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 6 点)"
    x-axis ["2026-12-04", "2026-12-09", "2026-12-23", "2026-12-25", "2027-01-01", "2027-01-02"]
    y-axis "stars" 90 --> 97
    line [91, 92, 93, 95, 96, 96]
```

2026-12-04 91 → 2027-01-02 96（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `36739c691ab9` · [字段定义](../../DATASET.md)*
