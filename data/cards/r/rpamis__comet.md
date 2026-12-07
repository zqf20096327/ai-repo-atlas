# rpamis/comet

⭐ 3,336 · JavaScript · MIT · 推送 2026-12-06 · [GitHub](https://github.com/rpamis/comet) · [官网](https://docs.comet.rpamis.com) · 组织维护 · 中文 README

**面向 agent 的可恢复长任务工作流与 Skill 平台**

为 agent 提供可恢复的长时任务工作流与 Skill 平台：内置 Native（仅依赖自身 Runtime，面向强模型）与 Classic（保留 OpenSpec + Superpowers 五阶段治理）两条工作流；通过 Comet Any 与 JavaScript/TypeScript SDK 将已有 Skills 和工具组合成带用户确认、结果校验与中断恢复的工作流；Comet Eval 提供 Rubric、Pass@k、Pass^k 评分以评估 Skill。纯 Node.js Runtime 支持 Windows/macOS/Linux，任务状态存于项目内以支持中断后恢复，并提供三栏 Dashboard。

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

- Native/Classic 双工作流，`/comet` 按项目配置确定性转发
- SDK（@rpamis/comet/runtime）编排工具/Skill 步骤、审批与中断恢复
- Comet Eval 用 Rubric/Pass@k/Pass^k 评分评估 Skill，支持接入 LangSmith
- 纯 Node.js 跨平台 Runtime，无需 Bash/WSL，任务状态支持恢复

## 适用场景

- 把需求从确认到验收归档交给 agent 工作流执行
- 将已有 Skills 组合成可安装分发的工作流应用
- 为自建 Skill 建立可复现的评估与迭代流程

## 场景标签

`Agent 框架` `编码 Agent` `模型评测` · 领域:Agent 开发

## 证据(README 行号)

> L57: **Comet is a resumable long-running task workflow and Skill platform for agents.**
> L63: Use Comet Any or the SDK to combine existing Skills and tools into workflows with user confirmation, outcome valida
> L65: Use Comet Eval to evolve your Skills with scientific **Rubric**, **Pass@k**, and **Pass^k** scoring.

## 星数曲线

```mermaid
xychart-beta
    title "rpamis/comet 星数(近 25 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07"]
    y-axis "stars" 3219 --> 3346
    line [3229, 3283, 3290, 3292, 3294, 3295, 3298, 3299, 3298, 3303, 3306, 3305, 3307, 3311, 3313, 3316, 3322, 3324, 3322, 3326, 3330, 3332, 3333, 3335, 3336]
```

2026-11-07 3,229 → 2026-12-07 3,336（+107）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `532ba871cbb4` · [字段定义](../../DATASET.md)*
