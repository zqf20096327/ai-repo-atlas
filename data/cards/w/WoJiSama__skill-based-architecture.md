# WoJiSama/skill-based-architecture

⭐ 644 · Shell · MIT · 推送 2026-12-15 · [GitHub](https://github.com/WoJiSama/skill-based-architecture) · 个人维护 · 中文 README

**为编码 Agent 生成项目级 Skill 的元技能**

SBA 是一个'生成技能的技能'：指向任意代码库后，由 Agent 盘点仓库中的既有指令条目，将项目规则、业务含义与工作流提炼为 skills/<name>/ 目录，作为各编码 Agent 查询的单一事实来源。核心机制包括任务路由（routing.yaml 选择工作流）、按需加载决策相关证据、写入前只读预览（CREATE/PRESERVE/CONFLICT）与失败回滚。适用于规则散落在 AGENTS.md/CLAUDE.md/Cursor rules 等多处的项目；小型仓库被明确列为不适用场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 将散落的 agent 指令合并为单一 skills/<name>/ 来源
- 按仓库证据自动派生 direct/folder/broad 三种下游形态
- 写入前只读预览与失败时新建路径回滚
- 适配 Claude Code、Cursor、Codex、Windsurf、Gemini CLI 等多类 harness

## 适用场景

- 项目规则在多个 agent 入口文件间重复或矛盾时做统一迁移
- 让不同编码 harness 共享同一套项目知识而无需维护多套规则
- 沉淀反复出现的任务流程与验证后的失败教训

## 场景标签

`提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  Make your coding agent follow the project's real rules, business meaning, and definition of done.
> L8:  SBA is a Skill, not an agent operating system, task database, or execution runtime.
> L28: SBA gives the Agent a project-level operating contract. The Agent inventories the repository, selects one workflow,

## 星数曲线

```mermaid
xychart-beta
    title "WoJiSama/skill-based-architecture 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-10", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-25", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 630 --> 645
    line [631, 632, 633, 634, 637, 638, 639, 640, 641, 642, 644, 644]
```

2026-12-03 631 → 2027-01-01 644（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `61a048e37750` · [字段定义](../../DATASET.md)*
