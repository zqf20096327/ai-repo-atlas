# Jovancoding/Network-AI

⭐ 95 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**给多智能体 AI 系统提供共享状态、护栏与预算的 TypeScript 编排库**

TypeScript/Node.js 多智能体编排器，为任意 agent 技术栈增加协调层：原子 propose→validate→commit 黑板防止并行 agent 写竞争，FSM 治理、每 agent token 上限、HMAC/Ed25519+ML-DSA-65 审计链与权限门控；GovernedModelGateway 处理模型拒绝→回退→计费链。提供 33 个框架适配器，可作为库、MCP 服务器、CLI、Claude Code 插件、Gemini CLI 扩展或 OpenClaw skill 使用，需 Node.js 20.19+。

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

- 原子 propose→validate→commit 黑板锁，防止并行 agent 的 last-write-wins 分裂状态
- 33 个框架适配器，覆盖 LangChain、AutoGen、CrewAI、MCP、OpenAI Agents SDK 等
- GovernedModelGateway 处理模型拒绝检测、跨模型回退与回退积分重定价
- 可选 ASI Strict Mode：ProofGate、BFT 共识、审计回执与密码激活的 kill switch

## 适用场景

- 多个并行 agent 共享状态时防止写入竞争与分裂脑
- 为 agent 调用设置 token/USD 预算与审计日志
- 按 OWASP Agentic AI Top 10 逐项部署治理控制
- 需要全局停止开关的生产 agent 集群运维

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L40: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L45: - **33 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe
> L57: - A **TypeScript/Node.js library** — `import { createSwarmOrchestrator } from 'network-ai'`

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 5 点)"
    x-axis ["2026-12-02", "2026-12-09", "2026-12-23", "2026-12-25", "2026-12-31"]
    y-axis "stars" 90 --> 96
    line [91, 92, 93, 95, 95]
```

2026-12-02 91 → 2026-12-31 95（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `bbe29dc018a4` · [字段定义](../../DATASET.md)*
