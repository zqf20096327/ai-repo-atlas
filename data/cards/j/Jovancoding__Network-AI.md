# Jovancoding/Network-AI

⭐ 95 · TypeScript · MIT · 推送 2026-12-26 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**给多智能体系统提供共享状态、护栏与预算的协调层**

TypeScript/Node.js 多智能体编排器，为 AI agent 栈加入协调、护栏与治理：原子化的共享黑板（propose→validate→commit 加锁）、按 agent 的 token 预算、HMAC/Ed25519+ML-DSA-65 审计链、FSM 治理与权限门控。通过 33 个适配器对接 LangChain、AutoGen、CrewAI、MCP 等框架。可作为库、MCP server、CLI、Claude Code 插件、Gemini CLI 扩展或 OpenClaw 技能运行。另含模型交互治理（拒绝检测、跨模型回退、计费重定价）与可选的严格模式及租约运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 共享黑板以 propose→validate→commit 原子操作防止并行 agent 写冲突
- 33 个框架适配器（LangChain、AutoGen、CrewAI、MCP 等）
- GovernedModelGateway 处理模型拒绝→回退→计费链并做 USD 预算核算
- 可选 ASI 严格模式：证明门控、BFT 共识、审计回执与密码 kill switch

## 适用场景

- 多个并行 agent 写同一共享状态时防止覆盖与脑裂
- 为 agent 团队设置 token/美元预算与权限门控
- 需要统一 kill switch 与审计链的生产 agent 部署
- 跨多个 agent 框架统一协调而不重写胶水代码

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L31: - **33 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `d6e82f30be1d` · [字段定义](../../DATASET.md)*
