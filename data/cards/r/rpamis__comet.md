# rpamis/comet

⭐ 3,338 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/rpamis/comet) · [官网](https://docs.comet.rpamis.com) · 组织维护 · 中文 README

**面向 agent 的可恢复长任务工作流与 Skill 平台**

Comet 是面向 agent 的可恢复长时任务工作流与 Skill 平台：提供 Native（强模型自由规划）与 Classic（OpenSpec+Superpowers 五阶段治理）两条工作流，通过 SDK 组合工具与 Skill、支持用户确认、结果校验与中断恢复，任务状态存于项目内可跨会话续跑；附带 Supervisor Changes 多 agent 并行交付、Personal/Project Memory、Dashboard，以及基于 Rubric、Pass@k、Pass^k 的 Skill 评测。以 npm 包分发，纯 Node.js 运行时支持 Windows/macOS/Linux。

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

- 可恢复长任务工作流：状态存于项目，中断或换会话后可续跑
- Native/Classic 双工作流，配置驱动统一入口 /comet
- Supervisor Changes 将目标拆为 DAG 子变更，多 agent 在隔离 worktree 实现并按序集成
- Comet Eval 用 Rubric、Pass@k、Pass^k 对 Skill 打分，支持接入 LangSmith

## 适用场景

- 把需求到验收归档的开发任务交给 agent 分阶段推进
- 在多个 agent 会话间保持任务状态并中断续跑
- 为自己的 Skill 建立可复现的评测与迭代流程
- 沉淀个人偏好与项目知识供后续任务复用

## 场景标签

`多智能体` `工作流自动化` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L61: **Comet is a resumable long-running task workflow and Skill platform for agents.**
> L76: > - **Comet SDK**: Combine tools, Skills, user confirmation, parallel tasks, and subflows through public JavaScript
> L103: - **Composable Skill Runtime SDK** — `@rpamis/comet/runtime` orchestrates Skill/tool steps, approval, outcome vali

## 星数曲线

```mermaid
xychart-beta
    title "rpamis/comet 星数(近 23 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-11"]
    y-axis "stars" 3290 --> 3342
    line [3294, 3295, 3298, 3299, 3298, 3303, 3306, 3305, 3307, 3311, 3313, 3316, 3322, 3324, 3322, 3326, 3330, 3332, 3333, 3335, 3336, 3338, 3338]
```

2026-11-12 3,294 → 2026-12-11 3,338（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-11 · 置信度 high · 依据 README sha `ec8b89486bcc` · [字段定义](../../DATASET.md)*
