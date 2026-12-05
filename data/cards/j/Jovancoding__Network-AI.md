# Jovancoding/Network-AI

⭐ 91 · TypeScript · MIT · 推送 2026-12-04 · [GitHub](https://github.com/Jovancoding/Network-AI) · [官网](https://network-ai.org/) · 个人维护

**TypeScript/Node 多智能体编排库：共享状态、护栏与跨框架适配**

为 AI agent 技术栈提供协调层的 TypeScript/Node.js 编排器：以原子 propose→validate→commit 的共享黑板解决并行 agent 写竞争，提供 FSM 治理、token 预算、审计签名与权限门控；含 32 个框架适配器（LangChain、AutoGen、CrewAI、MCP 等）以库、MCP server、CLI、插件等形式使用。v5.13 的 GovernedModelGateway 将模型拒绝→回退→计费链路收拢为单次治理调用。提供 OWASP Agentic AI Top 10 覆盖表与可选的 ASI 严格模式。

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

- 共享黑板加锁的原子 propose→validate→commit 写入
- 32 个跨框架适配器，覆盖 LangChain/AutoGen/CrewAI/MCP 等
- GovernedModelGateway 治理拒绝检测、跨模型回退与预算计费
- 可选 ASI 严格模式：证明携带动作、BFT 共识、审计回执与停机开关

## 适用场景

- 为多个并行 agent 构建带锁的共享状态协调
- 对 agent 与模型交互做预算、审计与回退治理
- 让一套编排代码接入 32 种 agent 框架与模型端点
- 对高能力 agent 部署启用审批与停机控制

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L26: Network-AI is a TypeScript/Node.js multi-agent orchestrator that adds coordination, guardrails, and governance to a
> L31: - **32 adapters** — LangChain (+ streaming), AutoGen, CrewAI, OpenAI Assistants, OpenAI Responses (Assistants succe

## 星数曲线

```mermaid
xychart-beta
    title "Jovancoding/Network-AI 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-16", "2026-11-23", "2026-12-05"]
    y-axis "stars" 78 --> 92
    line [80, 79, 87, 88, 89, 90, 91, 91]
```

2026-11-02 80 → 2026-12-05 91（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `9fd0fab64a6a` · [字段定义](../../DATASET.md)*
