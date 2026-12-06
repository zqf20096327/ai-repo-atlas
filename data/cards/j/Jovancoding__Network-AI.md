# Jovancoding/Network-AI

⭐ 91 · TypeScript · MIT · 推送 2026-12-05 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**TypeScript 多 Agent 编排器：共享状态、护栏与 32 个框架适配器**

面向 TypeScript/Node.js 的多 Agent 编排库，通过原子黑板（propose→validate→commit 加锁）解决并行 Agent 写共享状态时的覆盖问题，提供 FSM 治理、token 预算、HMAC/Ed25519+ML-DSA-65 审计链与权限门控。以库、MCP server、CLI、Claude Code 插件、Gemini CLI 扩展、OpenClaw skill 六种形式交付，附 32 个框架适配器与可选的 ASI 严格模式、租约制长期运行模块。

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

- 带锁共享黑板，propose→validate→commit 防止并行 Agent 状态覆盖
- 32 个框架适配器（LangChain/AutoGen/CrewAI/OpenAI Assistants 等）
- GovernedModelGateway 治理模型拒绝→回退→计费链路，含按模型 USD 预算
- 可选 ASI 严格模式：证明携带操作、BFT 共识、审计员回执、终止开关

## 适用场景

- 多个并行 Agent 共写状态时防止结果互相覆盖
- 为 LLM 调用加预算、审计与跨模型回退治理
- 按 OWASP Agentic AI 清单为 Agent 系统补充安全控制
- 让 Agent 长期运行且由操作员签名租约约束

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L31: - **32 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe
> L44: - An **MCP server** — `npx -y -p network-ai@7.4.0 network-ai-server --port 3001`

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 7 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-23", "2026-12-06"]
    y-axis "stars" 78 --> 92
    line [79, 87, 88, 89, 90, 91, 91]
```

2026-11-06 79 → 2026-12-06 91（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `9a7693abfe3d` · [字段定义](../../DATASET.md)*
