# Jovancoding/Network-AI

⭐ 95 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**给多 agent 编排加协调、护栏与预算控制的 TypeScript 运行层**

TypeScript/Node.js 的多 agent 编排器，为任意 agent 技术栈提供协调、护栏与治理：带锁的共享黑板（propose→validate→commit 原子写入）、FSM 治理、每 agent token 上限、HMAC/Ed25519+ML-DSA-65 审计链、可关停的 kill switch。提供 33 个适配器接入 LangChain、AutoGen、CrewAI、MCP 等框架，并覆盖 OWASP Agentic AI Top 10 风险清单的对照表。可作为库、MCP server、CLI、Claude Code 插件、Gemini CLI 扩展或 OpenClaw skill 运行。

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

- 带锁共享黑板，原子 propose→validate→commit 防止并行 agent 写冲突
- GovernedModelGateway 治理模型拒绝→回退→计费链路并按模型做 USD 预算核算
- 33 个跨框架适配器（LangChain/AutoGen/CrewAI/MCP 等）
- OWASP Agentic AI Top 10 各风险给出对应控制项，可用 verifyOwaspCoverage() 程序化校验

## 适用场景

- 多个并行 agent 写共享状态时防止结果相互覆盖
- 为 agent 团队设置 token/美元预算与审批门控
- 需要一键停掉所有在跑 agent 组件的运维场景
- 跨多个 agent 框架做统一协调而不改造成本

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L31: - **33 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe
> L44: - An **MCP server** — `npx -y -p network-ai@9.0.0 network-ai-server --port 3001`

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 5 点)"
    x-axis ["2026-11-28", "2026-12-09", "2026-12-23", "2026-12-25", "2026-12-27"]
    y-axis "stars" 90 --> 96
    line [91, 92, 93, 95, 95]
```

2026-11-28 91 → 2026-12-27 95（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `118d11b9288a` · [字段定义](../../DATASET.md)*
