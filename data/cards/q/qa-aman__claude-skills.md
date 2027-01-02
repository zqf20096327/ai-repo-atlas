# qa-aman/claude-skills

⭐ 38 · Python · MIT · 推送 2027-01-01 · [GitHub](https://github.com/qa-aman/claude-skills) · 个人维护

**按职位组织的 187 个 Claude Code 技能插件集合**

将 187 个技能按 19 种职位（PM、QA、工程师、设计师、DevOps、领导力等）打包为 Claude Code 插件，每个技能基于某本方法论书籍或框架（如 Shape Up、TDD、SRE），通过 `/role-skills:<skill-name>` 命令触发或由 Claude 自动调用。提供两种安装方式：插件市场一条命令安装并随 `/plugin update` 更新，或脚本将技能复制到 `.claude/skills/` 目录，支持全局与项目两种作用域，按角色选择性安装。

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

- 187 个技能覆盖 19 种职位角色，按 `--role` 选择安装
- 技能以方法论书籍/框架为底本（Shape Up、TDD、SRE、Radical Candor 等）
- 插件市场一键安装，通过 /plugin update 获取更新
- 支持全局（~/.claude/skills/）与项目级（./.claude/skills/）两种安装作用域

## 适用场景

- 给产品团队安装 write-prd、prioritization 等 PM 技能辅助日常文档撰写
- 为工程团队配置 code-review、write-tests 等 TDD 风格技能
- 按项目统一团队技能配置，让成员共享同一套工作流

## 场景标签

`提示工程` `代码审查` `精选清单` · 领域:Agent 开发

## 证据(README 行号)

> L10: A curated collection of Claude Code skills organized by job role. Each skill is a packaged workflow grounded in a p
> L12: **187 skills across 19 roles.** PM, QA, Engineer, Designer, DevOps, Leadership, Program Delivery, Customer Success,

## 星数曲线

```mermaid
xychart-beta
    title "qa-aman/claude-skills 星数(近 9 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-15", "2026-12-16", "2026-12-22", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 26 --> 39
    line [27, 28, 29, 30, 34, 35, 37, 38, 38]
```

2026-12-04 27 → 2027-01-02 38（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `cc9a560e7a25` · [字段定义](../../DATASET.md)*
