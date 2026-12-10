# socket-link/ampere

⭐ 40 · Kotlin · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/socket-link/ampere) · 个人维护

**Kotlin 多平台 AI agent 框架：每个决策发出可查询的结构化事件**

Ampere 是一个 Kotlin Multiplatform 框架，核心机制是让 agent 认知过程中的每个阶段（PROPEL 循环：感知/回忆/观察/规划/执行/学习）都发出结构化事件，实现内建于架构的可观测性，而非事后附加。事件总线可被 CLI TUI 实时展示，也可通过 ampere-core 嵌入 Kotlin 项目订阅。多 agent 并行时可互相观察推理过程实现反应式协调；agent 置信度低于阈值时可升级给人工。发布于 Maven Central，要求 Java 21+；库中 AgentTeam DSL 已弃用，托管运行尚待实现，当前需经 CLI 运行 agent。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个认知阶段发出结构化事件，内建可观测性
- Tickets/Tasks/Plans/Meetings/Outcomes/Knowledge 六类协调原语
- PROPEL 六阶段认知循环（Perceive→Recall→Observe→Plan→Execute→Learn）
- 置信度低于可配置阈值时升级给人工

## 适用场景

- 实时观察多 agent 系统中各 agent 的推理与协调过程
- 在 Kotlin 项目中嵌入 agent 事件订阅与审计
- 在 agent 决策不确定时实时人工介入

## 场景标签

`Agent 框架` `多智能体` · 领域:Agent 开发

## 证据(README 行号)

> L9: Ampere is a Kotlin Multiplatform framework where every agent decision emits a structured, queryable event — providin
> L11: When Ampere runs multiple agents in parallel, this open architecture allows each agent to observe, coordinate, and 

## 星数曲线

```mermaid
xychart-beta
    title "socket-link/ampere 星数(近 2 点)"
    x-axis ["2026-11-11", "2026-12-10"]
    y-axis "stars" 39 --> 41
    line [40, 40]
```

2026-11-11 40 → 2026-12-10 40（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `3006b14b7651` · [字段定义](../../DATASET.md)*
