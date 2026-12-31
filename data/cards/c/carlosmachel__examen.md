# carlosmachel/examen

⭐ 22 · C# · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/carlosmachel/examen) · [官网](https://carlosmachel.github.io/examen/) · 个人维护

**.NET 编写的 AI 编码 Agent 确定性执行框架**

用 C#/.NET 10 实现的 AI 编码 Agent 运行框架（harness）：将 LLM 编码 agent 约束在有限状态机（FSM）中，设置两个人工审批检查点，并以真实的构建/测试验证作为交付门槛。提供 CLI（Examen.Cli）与 C# MCP Server（Examen.Mcp）两种驱动方式，支持多 LLM 提供商按角色路由（Azure OpenAI、OpenAI、Ollama/LM Studio 等 OpenAI 兼容端点）、Git worktree 隔离、双层受保护路径防御、对抗性只读评审与 OpenTelemetry/FinOps 观测。当前仅实现 .NET 构建验证适配器；含 438 个确定性离线 xUnit 测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 有限状态机编排，含两个人工审批检查点与 MaxAttempts=3 的有界重试
- 多提供商按角色 LLM 路由：Azure OpenAI、OpenAI、Ollama/LM Studio 等 OpenAI 兼容端点
- Git worktree 隔离与双层受保护路径防御，构建/测试确定性验证作为交付门槛
- 提供 CLI 与 MCP Server（stdio，10 工具）两种驱动方式，人工确认经 MCP form elicitation

## 适用场景

- 在受控状态机内运行 AI 编码 agent，构建或测试不通过即不交付
- 需要人工在关键节点审批 agent 产出（规格与验收）的团队流程
- 通过 Claude Code、VS Code 等 MCP 客户端驱动完整编码工作流

## 场景标签

`Agent 框架` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L14: **Examen** is a clean-room, deterministic **harness for AI coding agents** written in **C# / .NET 10** (`Examen.sln
> L28: - **Multi-Provider LLM Registry & Per-Role Routing (ADR-008):** Built-in providers for **Azure OpenAI / Azure AI Fo

## 星数曲线

```mermaid
xychart-beta
    title "carlosmachel/examen 星数(近 6 点)"
    x-axis ["2026-12-16", "2026-12-17", "2026-12-19", "2026-12-24", "2026-12-30", "2026-12-31"]
    y-axis "stars" 15 --> 23
    line [16, 18, 19, 18, 22, 22]
```

2026-12-16 16 → 2026-12-31 22（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `fedb643780f6` · [字段定义](../../DATASET.md)*
