# qa-aman/claude-skills

⭐ 34 · Python · MIT · 推送 2026-12-22 · [GitHub](https://github.com/qa-aman/claude-skills) · 个人维护

**面向 PM/QA/工程/设计等 19 个职业角色的 Claude Code 技能合集（187 个）**

按职业角色组织的 Claude Code 技能合集，共 187 个技能覆盖 19 个角色（PM、QA、工程师、设计师、DevOps、领导力、销售、市场等），每个技能打包成基于某本书籍或方法论的工作流，可通过 /skill-name 命令触发或由 Claude 自动调用。以 Claude Code 插件形式分发（/plugin marketplace add 一条命令安装，更新经 /plugin update），也可用 install.sh 脚本将单个角色的技能以普通 skills 形式复制到 .claude/skills/，支持全局与项目两种安装范围。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 187 个技能覆盖 19 个职业角色，每个技能注明所依据的方法论来源
- 以 Claude Code 插件分发，安装一次后经 /plugin update 获取更新
- install.sh 脚本支持按角色安装，全局（~/.claude/skills/）与项目两种范围
- 技能以 /role-skills:<skill-name> 命名空间方式调用

## 适用场景

- 给 Claude Code 安装按职业角色的技能，用于写 PRD、测试策略、代码评审等工作流
- 团队统一安装同一组技能以遵循项目工作约定
- 按方法论书籍（Shape Up、TDD、SRE 等）查找对应的结构化工作流

## 场景标签

`提示工程` `代码审查` · 领域:Agent 开发

## 证据(README 行号)

> L10: A curated collection of Claude Code skills organized by job role. Each skill is a packaged workflow grounded in a p
> L12: **187 skills across 19 roles.** PM, QA, Engineer, Designer, DevOps, Leadership, Program Delivery, Customer Success,

## 星数曲线

```mermaid
xychart-beta
    title "qa-aman/claude-skills 星数(近 6 点)"
    x-axis ["2026-11-24", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-23"]
    y-axis "stars" 26 --> 35
    line [27, 28, 29, 30, 34, 34]
```

2026-11-24 27 → 2026-12-23 34（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `43dbc4ee425e` · [字段定义](../../DATASET.md)*
