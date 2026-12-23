# rpamis/comet

⭐ 3,350 · JavaScript · MIT · 推送 2026-12-21 · [GitHub](https://github.com/rpamis/comet) · [官网](https://docs.comet.rpamis.com) · 组织维护 · 中文 README

**面向 agent 的长任务工作流与 Skill 平台：需求到验收可续跑**

Comet 是面向 agent 的可续跑长任务工作流与 Skill 平台：提供 Native（仅靠自身运行时驱动强模型）与 Classic（OpenSpec+Superpowers 五阶段治理）两条工作流，覆盖从需求、实现、验证到归档的开发任务；通过 Supervisor Change 将复杂需求拆为子变更 DAG，在隔离 worktree 中由多个 agent 并行实现与验证。Comet Any 与 SDK 将既有 Skill 组合为带用户确认、结果校验与中断恢复的工作流；Comet Eval 以 Rubric、Pass@k、Pass^k 评估 Skill，支持离线诊断。提供 CLI、npm 包与 Windows/macOS/Linux 桌面应用（x64 与 ARM64），内置 Dashboard Agent 聊天、Git 审查与 Personal/Project Memory。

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

- Native 与 Classic 双工作流，长任务可中断恢复（comet status / resume-probe）
- Supervisor Change 多 agent 并行交付与有序集成
- Comet Eval 支持 Rubric、Pass@k、Pass^k 评分与离线诊断
- Comet Desktop 桌面应用覆盖 Windows/macOS/Linux，内置 Dashboard 与 Git 审查

## 适用场景

- 把复杂需求拆成多个可独立实现验证的子变更并协调交付
- 为团队沉淀可复用的 Skill 并用科学评分持续评估演进
- 跨会话保存个人偏好与项目知识，减少重复交代上下文

## 场景标签

`多智能体` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L59: **Comet is a resumable long-running task workflow and Skill platform for agents.**
> L61: It provides two independent requirements workflows: Native for strong models, powered only by Comet's own runtime, 
> L67: Use Comet Eval to evolve your Skills with scientific **Rubric**, **Pass@k**, and **Pass^k** scoring.

## 星数曲线

```mermaid
xychart-beta
    title "rpamis/comet 星数(近 23 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 3308 --> 3353
    line [3311, 3313, 3316, 3322, 3324, 3322, 3326, 3330, 3332, 3333, 3335, 3336, 3338, 3341, 3344, 3345, 3348, 3349, 3350, 3347, 3348, 3349, 3350]
```

2026-11-24 3,311 → 2026-12-23 3,350（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `e6f19571fa99` · [字段定义](../../DATASET.md)*
