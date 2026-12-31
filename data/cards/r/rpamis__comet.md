# rpamis/comet

⭐ 3,349 · JavaScript · MIT · 推送 2026-12-30 · [GitHub](https://github.com/rpamis/comet) · [官网](https://docs.comet.rpamis.com) · 组织维护 · 中文 README

**面向 agent 开发者的可恢复长任务工作流与 Skill 平台**

Comet 定位为 agent 的可恢复长时运行任务工作流与 Skill 平台，面向使用 Codex/Claude Code 等编码 agent 的开发者。提供两条独立工作流：仅依赖自身 Runtime 的 Native 工作流，以及保留 OpenSpec + Superpowers 阶段治理模型的 Classic 工作流；通过 SDK 将 Skills 与工具组合为带用户确认、结果校验与中断恢复的工作流，Comet Eval 以 Rubric、Pass@k、Pass^k 对 Skill 打分。另提供桌面版 Dashboard、多仓库工作区、Personal/Project Memory。通过 npm 分发，桌面端支持 Windows/macOS/Linux。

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

- 可恢复长任务工作流：状态机、阶段检查与中断恢复（comet status / resume-probe）
- Supervisor Change 将复杂需求拆为子变更 DAG，多 agent 在隔离 worktree 并行实现与验证
- Comet Eval 用 Rubric、Pass@k、Pass^k 对 Skill 做离线评测与诊断
- Comet SDK（JS/TS）编排 Skill/工具步骤、审批与恢复，Personal/Project Memory 复用偏好与经验

## 适用场景

- 把需求到验收归档的开发任务交给 agent 工作流管理并在中断后续跑
- 将大型需求拆分为多个子变更，分配给多个 agent 并行交付
- 用 Eval 指标评估并迭代自己的 Skill
- 通过 Dashboard 查看 Git 变更、审批工具调用与运行记录

## 场景标签

`多智能体` `工作流自动化` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L59: **Comet is a resumable long-running task workflow and Skill platform for agents.**
> L97: - **Composable Skill Runtime SDK** — `@rpamis/comet/runtime` orchestrates Skill/tool steps, approval, outcome valid

## 星数曲线

```mermaid
xychart-beta
    title "rpamis/comet 星数(近 23 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 3328 --> 3352
    line [3330, 3332, 3333, 3335, 3336, 3338, 3341, 3344, 3345, 3348, 3349, 3350, 3347, 3348, 3349, 3350, 3348, 3347, 3346, 3348, 3347, 3348, 3349]
```

2026-12-02 3,330 → 2026-12-31 3,349（+19）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `ecd24675623a` · [字段定义](../../DATASET.md)*
