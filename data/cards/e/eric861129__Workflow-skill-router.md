# eric861129/Workflow-skill-router

⭐ 18 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/eric861129/Workflow-skill-router) · [官网](https://huangchiyu.com/Workflow-skill-router/) · 个人维护 · 中文 README

**给 Claude Code/Codex 按 phase 路由 Skill 的工作流插件**

面向 Claude Code 与 Codex 的开源插件，在 agent 开始工作前按配置的 Skill Tree（Profile）为当前 phase 选择主导 Skill 并仅加载该 phase 所需支持，路由计划可检视。本地运行时用确定性规则做工作分类与 Profile 匹配，区分 planned 与 actual Skill 使用，带显式 Skill Lock 与同意状态机。安装提供 Plugin+MCP 与 standalone Skill（无 MCP 运行时、无法持久化同意状态）两种模式，评测为单次探索性对比、未经同行评审。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 phase 一个主导 Skill，仅加载该 phase 所需支持
- 工作流存为个人/工作区 Profile（JSON Skill Tree），Claude Code 与 Codex 共享
- Runtime Capability Discovery 区分已安装/可用/已授权五类事实
- Skill Lock：用户点名 Skill 后额外支持需先经同意

## 适用场景

- 多个 Skill 重叠、每次都要说明用哪个的 agent 工作流
- 按规划-实现-验证分阶段推进并各设完成检查
- 跨项目恢复带依赖关系的工作图

## 场景标签

`编码 Agent` · 领域:编码与开发

## 证据(README 行号)

> L15: Workflow Skill Router is an open-source Plugin for Claude Code and Codex. Before your agent starts work, it picks t
> L89: The local runtime uses deterministic rules for work classification and profile matching. It does not install or act
> L143: `plan_work` combines **deterministic automatic classification** for the work envelope with an **optional determini

## 星数曲线

```mermaid
xychart-beta
    title "eric861129/Workflow-skill-router 星数(近 2 点)"
    x-axis ["2026-11-22", "2026-12-21"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-22 18 → 2026-12-21 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `ce0d647cc13d` · [字段定义](../../DATASET.md)*
