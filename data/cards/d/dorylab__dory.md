# dorylab/dory

⭐ 444 · TypeScript · Apache-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/dorylab/dory) · [官网](https://getdory.dev) · 组织维护

**人与 AI agent 协作的数据分析工作区（SQL 客户端 + 报告生成）**

Dory 是一个数据工作区：作为 SQL 客户端提供多标签查询编辑器、数据库对象浏览、模式关系图、结果图表化与导出；对 ClickHouse 另提供慢查询/延迟/吞吐监控与用户权限管理。其 Work 模块让用户向 AI agent 提问，agent 依据项目知识库中的指标定义生成带图表的报告，报告可回退到 SQL 工作区继续分析。通过 MCP 服务器把已有数据库连接暴露给 Codex CLI、Claude Code 等外部 agent（只读 SQL）。支持 Homebrew/安装包/AppImage/.deb 桌面安装与 Docker Compose 自托管，Apache-2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多标签 SQL 编辑器、模式关系图（PNG/SVG 导出）与执行历史
- AI agent 基于团队知识库的指标定义生成图表报告，可在报告与 Work 之间往返分析
- 内置 MCP 服务器，Codex CLI / Claude Code 等客户端可复用 Dory 数据库连接并执行只读 SQL
- ClickHouse 深度集成：慢查询、错误、延迟、吞吐监控与用户/角色管理

## 适用场景

- 日常查询与浏览 ClickHouse/MySQL/PostgreSQL 等数据库
- 让 AI agent 按团队口径生成数据分析报告并继续追问
- 把本地数据库连接以 MCP 方式开放给外部编码 agent
- Docker Compose 自托管并按团队选择模型服务商

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A data analysis workspace where people and AI agents work together
> L12: Use Dory as your everyday SQL client to explore databases, run queries, and chart the results. In Work, you can als
> L104: Codex CLI, Claude Code, and other MCP clients can use the database connections you’ve already set up in Dory. An a

## 星数曲线

```mermaid
xychart-beta
    title "dorylab/dory 星数(近 15 点)"
    x-axis ["2026-11-30", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 319 --> 455
    line [330, 332, 333, 336, 338, 340, 345, 350, 352, 353, 360, 386, 411, 444, 444]
```

2026-11-30 330 → 2026-12-29 444（+114）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 low · 依据 README sha `5a9406182379` · [字段定义](../../DATASET.md)*
