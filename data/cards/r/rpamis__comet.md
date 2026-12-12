# rpamis/comet

⭐ 3,341 · JavaScript · MIT · 推送 2026-12-10 · [GitHub](https://github.com/rpamis/comet) · [官网](https://docs.comet.rpamis.com) · 组织维护 · 中文 README

**给 agent 的可恢复长任务工作流与 Skill 平台，含评测**

面向使用 Codex、Claude Code 等 agent 平台的开发者，把想法变成经评测的工作流。核心机制：Native 与 Classic 两条工作流（后者为 OpenSpec + Superpowers 五阶段状态机）、可恢复的任务状态存于项目目录、纯 Node.js 运行时免 Bash/WSL、SDK 编排 Skill 与工具并持久化执行记录、Supervisor Change 以 DAG 拆分多 agent 并行交付、Rubric/Pass@k/Pass^k 评测，另提供 Dashboard 与记忆/知识管理。以 npm 包分发。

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

- 可恢复长任务工作流：状态存项目目录，中断或换会话后可续
- 纯 Node.js 运行时，Windows/macOS/Linux 无需 Bash 或 WSL
- Comet Eval 用 Rubric、Pass@k、Pass^k 对 Skill 打分
- SDK（JavaScript/TypeScript）编排工具、Skill、用户确认与子流程

## 适用场景

- 从需求到验收归档跑通开发任务的 agent 工作流
- 复杂需求拆分为多个 agent 在隔离 worktree 并行实现与集成
- 为自建 Skill 做系统化评测与迭代
- 跨任务保留个人偏好与项目知识供后续会话复用

## 场景标签

`多智能体` `模型评测` `Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L52: **Comet is a resumable long-running task workflow and Skill platform for agents.**
> L94: - **Composable Skill Runtime SDK** — `@rpamis/comet/runtime` orchestrates Skill/tool steps, approval, outcome valid

## 星数曲线

```mermaid
xychart-beta
    title "rpamis/comet 星数(近 22 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12"]
    y-axis "stars" 3291 --> 3345
    line [3295, 3298, 3299, 3298, 3303, 3306, 3305, 3307, 3311, 3313, 3316, 3322, 3324, 3322, 3326, 3330, 3332, 3333, 3335, 3336, 3338, 3341]
```

2026-11-13 3,295 → 2026-12-12 3,341（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `334978b47584` · [字段定义](../../DATASET.md)*
