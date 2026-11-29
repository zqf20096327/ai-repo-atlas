# Jovancoding/Network-AI

⭐ 91 · TypeScript · MIT · 推送 2026-11-23 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**给 AI agent 技术栈提供协调、护栏与治理的多 agent 编排器**

TypeScript/Node.js 编写的多 agent 编排器，为任意 agent 技术栈提供共享黑板（带原子 propose→validate→commit 锁）、护栏与预算、审计追踪和跨框架协调。提供 32 个适配器连接 LangChain、AutoGen、CrewAI、MCP 等框架。可作为库、MCP 服务器、CLI、Claude Code 插件、Gemini CLI 扩展使用。v5.13 引入 GovernedModelGateway 处理模型拒绝、回退与计费链路；v6 提供可选的 ASI 严格模式（证明携带动作、BFT 共识、审计回执、终止开关）与操作员签核租约的持久运行时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 带锁的共享黑板，防止并行 agent 写入竞争
- 32 个框架适配器（LangChain/AutoGen/CrewAI/MCP 等），无需胶水代码
- GovernedModelGateway 治理模型拒绝→回退→计费链路
- 可选 ASI 严格模式：证明携带动作、BFT 共识、终止开关

## 适用场景

- 协调多个并行 agent 共享状态并防止写入冲突
- 为 agent 的模型调用加预算、审计与回退策略
- 对接已有的 LangChain/AutoGen/CrewAI 项目做跨框架编排
- 需要人类可控租约与终止机制的长时运行 agent 系统

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L31: - **32 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe
> L44: - An **MCP server** — `npx -y -p network-ai@6.0.1 network-ai-server --port 3001`

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-23", "2026-11-29"]
    y-axis "stars" 78 --> 92
    line [79, 80, 79, 87, 88, 89, 90, 91, 91]
```

2026-10-27 79 → 2026-11-29 91（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `673b0a9cd21d` · [字段定义](../../DATASET.md)*
