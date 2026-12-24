# Jovancoding/Network-AI

⭐ 95 · TypeScript · MIT · 推送 2026-12-24 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**AI agent 编排治理层：为多智能体栈提供共享状态与护栏**

TypeScript/Node.js 多智能体编排器，向任意 agent 栈添加协调、护栏与治理。核心机制包括：带锁的原子黑板（propose→validate→commit）避免并行 agent 写冲突、FSM 治理与逐 agent token 预算、32 个框架适配器（LangChain/AutoGen/CrewAI/MCP 等）、模型交互层治理（拒绝检测→跨模型回退→计费重估）。可作为库、MCP 服务器、CLI、Claude Code 插件、Gemini CLI 扩展使用。提供 npm 安装。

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

- 原子黑板 propose→validate→commit 防并行写冲突
- 32 个框架适配器，含流式支持
- GovernedModelGateway：模型拒绝→回退→计费链统一治理
- OWASP Agentic AI Top 10 风险覆盖与可选 ASI 严格模式

## 适用场景

- 多个并行 agent 写共享状态时防止互相覆盖
- 给 agent 部署加护栏、预算与审计追踪
- 跨 LangChain/AutoGen/CrewAI 等框架协调 agent
- 需要紧急停止开关（kill switch）的长期运行 agent 系统

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L31: - **32 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe
> L44: - An **MCP server** — `npx -y -p network-ai@8.0.1 network-ai-server --port 3001`

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-09", "2026-12-23", "2026-12-24"]
    y-axis "stars" 90 --> 94
    line [91, 92, 93, 93]
```

2026-11-25 91 → 2026-12-24 93（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `759d53924a6f` · [字段定义](../../DATASET.md)*
