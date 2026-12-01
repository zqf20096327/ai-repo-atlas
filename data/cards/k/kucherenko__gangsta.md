# kucherenko/gangsta

⭐ 89 · Shell · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kucherenko/gangsta) · [官网](https://gangsta.page) · 个人维护

**面向开发者的规范驱动 AI Agent 技能框架**

以类组织层级结构组织 AI agent 的规范驱动开发框架：会话启动时引导 Don 编排者分析意图并路由到技能；构建功能时进入 6 阶段 Heist 流程（侦察、对抗性头脑风暴、规格起草、任务分解、TDD 并行执行、交付验证），每个阶段闸门需用户批准。框架维护 Family Ledger 跨会话记录洞察、失败与已完成任务，并通过 Omerta 五条治理规则约束 agent 行为。支持安装到 Cursor、Claude Code、GitHub Copilot、OpenCode、Codex、Gemini CLI 等多种 agent 环境。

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

- 6 阶段 Heist 流程：侦察→辩论→规格→分解→执行→交付，每阶段闸门需用户批准
- Family Ledger 跨会话维护洞察、失败记录与规则（Constitution）
- 多角色层级：Don/Consigliere/Underboss/Crew Lead/Worker/Associate
- TDD 强制执行与 Spec is Law 治理规则

## 适用场景

- 用规范驱动的多 agent 流程替代开放式迭代开发
- 在编码 agent 中强制执行 TDD 与规格一致性检查
- 为团队建立跨会话的开发知识沉淀机制

## 场景标签

`多智能体` `编码 Agent` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L5: An AI agentic skills framework for spec-driven development, built on the organizational model of mafia.
> L17: When you start a session, the framework bootstraps The Don — an orchestrator that analyzes your intent and routes t

## 星数曲线

```mermaid
xychart-beta
    title "kucherenko/gangsta 星数(近 5 点)"
    x-axis ["2026-10-29", "2026-11-06", "2026-11-12", "2026-11-13", "2026-12-01"]
    y-axis "stars" 84 --> 90
    line [85, 86, 87, 89, 89]
```

2026-10-29 85 → 2026-12-01 89（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `00ffaecce3a7` · [字段定义](../../DATASET.md)*
