# dorylab/dory

⭐ 352 · TypeScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/dorylab/dory) · [官网](https://getdory.dev) · 组织维护 · 中文 README

**人与 AI agent 协作的数据分析工作台与 SQL 客户端**

Dory 是一个数据分析工作台，日常作为 SQL 客户端使用：提供数据库浏览器、多标签 SQL 编辑器、结果图表导出、模式关系图与执行历史；针对 ClickHouse 提供慢查询、错误、延迟等监控面板与用户权限管理。在 Work 模式中可让 AI agent 基于项目知识库中的指标定义生成报告图表，报告可回到 SQL 工作区继续分析。桌面端通过 Homebrew 或安装包获取，另支持 Docker Compose 自托管，通过 MCP 向 Codex CLI、Claude Code 等外部客户端开放数据库连接。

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

- 数据库浏览器、多标签 SQL 编辑器、结果图表与导出、执行历史
- 模式关系图可搜索表、过滤 schema 并导出 PNG/SVG
- AI agent 基于项目知识库的指标定义生成报告，可继续追问分析
- MCP 服务端将已有数据库连接开放给 Codex CLI、Claude Code 等客户端

## 适用场景

- 日常浏览数据库、编写 SQL 并对结果做图表分析
- 让 AI agent 按团队指标定义生成可视化报告
- 监控 ClickHouse 集群的慢查询、错误与延迟
- 把已配置的数据库连接通过 MCP 共享给外部编码 agent

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A data analysis workspace where people and AI agents work together
> L12: Use Dory as your everyday SQL client to explore databases, run queries, and chart the results. In Work, you can als
> L102: Codex CLI, Claude Code, and other MCP clients can use the database connections you’ve already set up in Dory. An a

## 星数曲线

```mermaid
xychart-beta
    title "dorylab/dory 星数(近 14 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19"]
    y-axis "stars" 312 --> 353
    line [315, 316, 319, 327, 329, 330, 332, 333, 336, 338, 340, 345, 350, 350]
```

2026-11-20 315 → 2026-12-19 350（+35）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 mid · 依据 README sha `3ef028000fe8` · [字段定义](../../DATASET.md)*
