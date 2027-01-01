# devkindhq/evidence-dev-skills

⭐ 10 · MIT · 推送 2026-12-13 · [GitHub](https://github.com/devkindhq/evidence-dev-skills) · [官网](https://evidence.dev) · 组织维护

**教 AI 编码代理正确构建 Evidence.dev 页面的 9 个技能文档集**

由 Devkind 维护的非官方社区项目，为 SQL 优先的分析框架 Evidence.dev 提供 9 个 Agent Skills：每个技能是一个含 frontmatter 的 SKILL.md，覆盖核心概念、13 类图表、数据组件、输入控件、地图、UI 组件、11 种数据源接入、CLI 构建部署及自定义 Svelte 组件开发。静态 markdown，无 hooks/MCP 服务器，安装即用不运行代码。面向使用 Claude Code 或其他读取 SKILL.md 的代理的数据分析开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 9 个技能覆盖 Evidence.dev 从建页到部署的完整表面
- 遵循 Agent Skills 约定，兼容 Claude Code、skills.sh 及自建 agent 运行时
- 纯静态 markdown，安装使用时不执行任何代码、不收集数据
- 数据源技能覆盖 BigQuery/DuckDB/Snowflake 等 11 种以上来源

## 适用场景

- 让 AI 代理生成带日期筛选与图表的 Evidence 报表页
- 切换 DuckDB/Snowflake 数据源时让代理配置 connection.yaml
- 为团队搭建 BI 仪表盘时让代理正确使用 Evidence 组件语法

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: Agent Skills for Evidence.dev, the SQL-first analytics framework. Nine skills that teach AI coding agents (Claude Co
> L5: Built by Devkind. Maintained by Kazim Ali. An unofficial community project, not affiliated with or endorsed by Evide
> L66: This plugin is static markdown: nine `SKILL.md` files, with no hooks, commands, agents or MCP servers, and no code 

## 星数曲线

```mermaid
xychart-beta
    title "devkindhq/evidence-dev-skills 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-31 10 → 2027-01-01 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `9aa0905b71c0` · [字段定义](../../DATASET.md)*
