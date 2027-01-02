# Jovancoding/Network-AI

⭐ 96 · TypeScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**给多智能体系统加共享状态、护栏与预算的编排库**

TypeScript/Node.js 编写的多智能体编排器，以共享黑板（propose→validate→commit 原子写入）、护栏、令牌预算、审计日志与终止开关为多智能体栈提供协调与治理。提供 33 个框架适配器（LangChain、AutoGen、CrewAI、MCP 等），可作为库、MCP 服务器、CLI、Claude Code 插件或 Gemini CLI 扩展使用。含 GovernedModelGateway 的模型拒绝处理与跨模型回退计费链，OWASP Agentic AI Top 10 各项给出对应控制与可复现验证。需 Node.js 20.19+；README 明确其防事故而非沙箱。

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

- 共享黑板 propose→validate→commit 原子写入，避免并行智能体竞态
- 33 个框架适配器，跨 LangChain/AutoGen/CrewAI/MCP 等协调
- GovernedModelGateway 处理模型拒绝→回退→计费链并纳入预算与审计
- OWASP Agentic AI Top 10 各项给出控制项与 verifyOwaspCoverage() 程序化验证

## 适用场景

- 多个并行智能体共享状态时防止相互覆盖写入
- 为智能体设置令牌预算、权限门控与可审计的操作日志
- 需要随时终止失控智能体运行的部署场景

## 场景标签

`多智能体` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L40: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L45: - **33 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `4be8f8bc9fb6` · [字段定义](../../DATASET.md)*
