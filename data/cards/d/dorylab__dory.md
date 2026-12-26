# dorylab/dory

⭐ 386 · TypeScript · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/dorylab/dory) · [官网](https://getdory.dev) · 组织维护 · 中文 README

**给数据分析师与 AI agent 协作的 SQL 数据工作台**

数据工作区工具，包含 SQL 客户端（多标签编辑、数据库浏览、模式图、结果图表导出）与 Work 区域：AI agent 可依据项目知识库中的指标定义生成与更新报告。提供桌面版、在线试用与自托管部署；通过 MCP 将已配置的数据库连接开放给 Codex CLI、Claude Code 等外部 agent，仅允许只读 SQL。ClickHouse 有深度集成，提供监控仪表盘与用户权限管理，另支持 PostgreSQL、MySQL、Snowflake 等数据库。Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQL 客户端：多标签编辑、执行历史、模式图与结果图表导出
- AI agent 依据知识库指标定义生成与更新报告
- MCP 服务开放已有数据库连接给外部 agent（只读 SQL）
- ClickHouse 深度集成：慢查询监控与集群权限管理

## 适用场景

- 日常用 SQL 探索数据库并图表化结果
- 团队沉淀指标定义让 AI 按同一口径出报告
- 让 Codex/Claude Code 连接已有数据连接做只读分析
- 自托管部署集中管理团队数据访问

## 场景标签

`数据分析` `编码 Agent` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A data analysis workspace where people and AI agents work together
> L102: Codex CLI, Claude Code, and other MCP clients can use the database connections you’ve already set up in Dory. An a
> L87: |ClickHouse|✅ Deep integration|

## 星数曲线

```mermaid
xychart-beta
    title "dorylab/dory 星数(近 13 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26"]
    y-axis "stars" 324 --> 391
    line [329, 330, 332, 333, 336, 338, 340, 345, 350, 352, 353, 360, 386]
```

2026-11-27 329 → 2026-12-26 386（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `2b7b37894ecb` · [字段定义](../../DATASET.md)*
