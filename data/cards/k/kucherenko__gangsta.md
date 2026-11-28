# kucherenko/gangsta

⭐ 89 · Shell · MIT · 推送 2026-11-08 · [GitHub](https://github.com/kucherenko/gangsta) · [官网](https://gangsta.page) · 个人维护

**面向开发者的规格驱动 AI agent 技能框架**

以黑帮组织模型构建的 spec-driven 开发技能框架：会话启动时引导 Don 编排器，将开发任务组织为侦察、对抗辩论、规格起草、任务分解、并行执行、交付验证的 6 阶段 Heist 流程，每阶段门需用户批准；配合角色层级（Consigliere/Underboss/Crew Lead/Worker）、跨任务经验账本（Ledger）与五条治理法则。通过 skills CLI 或各 agent 的插件机制安装到 Cursor、Claude Code、GitHub Copilot、OpenCode、Codex、Gemini CLI 等环境，不提供独立模型或服务。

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

- 6 阶段 Heist 流程：侦察→辩论→规格→分解→执行→交付，每阶段门需用户批准
- 角色层级与子 agent：含安全审计、任务分解、TDD 强制的 Worker
- Family Ledger 跨任务记录洞察、失败与约束
- 支持 skills CLI 一次性安装到多个已检测到的 agent

## 适用场景

- 在 Claude Code 等 agent 环境中按规格驱动流程开发新功能
- 用对抗辩论（Multi-Agent Debate）打磨设计想法后再写规格
- 要求 agent 执行 TDD 与代码审查等开发纪律

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L5: An AI agentic skills framework for spec-driven development, built on the organizational model of mafia.
> L83: ## Installation

## 星数曲线

```mermaid
xychart-beta
    title "kucherenko/gangsta 星数(近 6 点)"
    x-axis ["2026-10-26", "2026-10-27", "2026-11-06", "2026-11-12", "2026-11-13", "2026-11-28"]
    y-axis "stars" 84 --> 90
    line [86, 85, 86, 87, 89, 89]
```

2026-10-26 86 → 2026-11-28 89（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `aa858949c9a6` · [字段定义](../../DATASET.md)*
