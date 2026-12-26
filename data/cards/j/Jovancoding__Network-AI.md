# Jovancoding/Network-AI

⭐ 95 · TypeScript · MIT · 推送 2026-12-25 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**给 AI agent 编排栈提供共享状态、护栏与治理的 TypeScript 库**

TypeScript/Node.js 的多 agent 编排器，为既有 agent 栈添加协调、护栏与治理层：原子 blackboard（propose→validate→commit）避免并行写入冲突，FSM 治理、token 预算、HMAC/Ed25519+ML-DSA-65 审计与权限门控；GovernedModelGateway 处理模型拒答→回退→计费链。提供 33 个框架适配器，可作为库、MCP server、CLI、Claude Code 插件、Gemini CLI 扩展或 OpenClaw 技能运行。README 注明严格模式非遏制证明，需配合 OS 级隔离。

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

- 共享 blackboard 原子提交，防止并行 agent 的 last-write-wins 分裂状态
- 33 个框架适配器（LangChain、AutoGen、CrewAI、MCP 等）
- GovernedModelGateway 统一处理拒答检测、跨模型回退与预算计费
- 可选 ASI 严格模式：证明携带动作、BFT 共识、kill switch 与租约运行时

## 适用场景

- 多 agent 并行写入共享状态时防止静默覆盖
- 为 agent 调用模型加预算、审计与拒答回退策略
- 需要统一 kill switch 和租约控制的长期运行 agent 集群

## 场景标签

`Agent 框架` `多智能体` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L26: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L31: - **33 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe
> L44: - An **MCP server** — `npx -y -p network-ai@8.4.1 network-ai-server --port 3001`

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-12-09", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 90 --> 96
    line [91, 92, 93, 95, 95]
```

2026-11-27 91 → 2026-12-26 95（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `566ea14f55bd` · [字段定义](../../DATASET.md)*
