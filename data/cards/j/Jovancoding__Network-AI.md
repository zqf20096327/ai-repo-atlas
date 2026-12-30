# Jovancoding/Network-AI

⭐ 95 · TypeScript · MIT · 推送 2026-12-29 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**给多 Agent 系统加共享状态、护栏与预算的 TS 编排库**

TypeScript/Node.js 多 Agent 编排器，为任意 Agent 技术栈提供协调、护栏与治理层：原子 blackboard（propose→validate→commit）避免并行 Agent 的竞态写入，提供每 Agent token 预算、HMAC/Ed25519+ML-DSA-65 审计链、权限门控与熔断 kill switch。33 个适配器对接 LangChain、AutoGen、CrewAI、MCP 等框架。可作为库、MCP server、CLI、Claude Code 插件等形式使用，需 Node.js 20.19+。自称捕捉事故而非沙箱。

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

- 原子 blackboard 共享状态，防止 last-write-wins 的 split-brain 失败
- GovernedModelGateway 治理模型拒答→回退→计费链路
- 33 个跨框架适配器（LangChain/AutoGen/CrewAI/MCP 等）
- 可选 ASI Strict Mode：BFT 共识、proof-carrying actions、kill switch

## 适用场景

- 多个并行 Agent 写共享状态时避免互相覆盖
- 为 Agent 团队设置 token/美元预算与审计日志
- 高风险部署中给 Agent 加审批门与熔断开关

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L40: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L45: - **33 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-09", "2026-12-23", "2026-12-25", "2026-12-30"]
    y-axis "stars" 90 --> 96
    line [91, 92, 93, 95, 95]
```

2026-12-01 91 → 2026-12-30 95（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `772aae24ea26` · [字段定义](../../DATASET.md)*
