# avatsaev/av-swe-skill

⭐ 22 · HTML · MIT · 推送 2026-12-17 · [GitHub](https://github.com/avatsaev/av-swe-skill) · 个人维护

**面向代码 Agent 的大规模软件工程计划管理技能**

以 Agent Skill 形式提供的软件工程项目管理工具：把大型工程组织为版本化、有序、带依赖关系的冲刺/任务计划，通过 backlog→in_progress→blocked→done 状态机逐冲刺执行，以 PLAN.md 为唯一事实源。提供九个操作（grill/scope/plan/implement 等），仅 implement 写源码，且每个任务以项目实际的 build/typecheck/lint/test 命令为完成门槛；支持子 Agent 并行与 git worktree 隔离，全程留可审计记录。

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

- 九个操作覆盖从需求盘问到冲刺执行的完整流程
- 任务状态机 + PLAN.md 单一事实源 + 可审计轨迹
- implement 以真实 build/test 命令作为任务完成门槛
- 支持子 Agent 并行任务与 git worktree 隔离提交

## 适用场景

- 把大型功能拆成有序冲刺交给编码 Agent 逐步执行
- 多个任务并行实施但需保证依赖顺序与构建通过
- 跨会话交接工程计划，让另一个 Agent 依据 PLAN.md 接手

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L3: An Agent Skill for managing a large-scale software engineering project
> L48: |`implement`|Execute one or more sprints through the state machine — independent tasks in parallel, dependent tasks
> L130: 4. **Build and test**: the task is done only when the build, the configured typecheck/lint gates, the tests and ev

## 星数曲线

```mermaid
xychart-beta
    title "avatsaev/av-swe-skill 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-28", "2026-12-02", "2026-12-16", "2026-12-20"]
    y-axis "stars" 18 --> 23
    line [19, 20, 21, 22, 22]
```

2026-11-21 19 → 2026-12-20 22（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `452dd229e32c` · [字段定义](../../DATASET.md)*
