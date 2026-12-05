# dorylab/dory

⭐ 330 · TypeScript · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/dorylab/dory) · [官网](https://getdory.dev) · 组织维护 · 中文 README

**人机协作的数据分析工作台：SQL 客户端加 AI agent**

面向数据分析场景的桌面工作台，兼作日常 SQL 客户端与 AI agent 协作环境：提供数据库浏览器、多标签 SQL 编辑器、结果集检查/图表导出、执行历史与查询保存；agent 可按项目知识库中的指标定义查询数据库并生成报告，用户可打开图表背后的 SQL 修改后重跑。支持通过 MCP 将已配置的数据库连接提供给 Codex CLI、Claude Code 等外部客户端，提供 macOS Homebrew/安装包、Windows 安装包与 Docker Compose 自托管部署，ClickHouse 为深度集成对象。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQL 工作区：schema 浏览、关系图、多标签编辑、结果图表与导出
- agent 按项目知识库中的指标定义生成报告，可从图表下钻到 SQL
- MCP 服务器将数据库连接暴露给 Codex CLI / Claude Code 等客户端
- ClickHouse 深度集成：慢查询、错误、延迟监控与用户/角色管理

## 适用场景

- 作为日常 SQL 客户端浏览 schema、写查询、出图表
- 让 agent 用团队统一的指标定义做数据分析并写入报告
- 把已有数据库连接通过 MCP 接入外部 coding agent
- 用 Docker Compose 自托管部署团队数据分析环境

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L5:  A data analysis workspace where people and AI agents work together
> L73: Use Dory as your daily SQL client to browse schemas, write queries, and inspect results. Open a query from a report
> L128: Dory Desktop stores workspace data, including SQL tabs and saved queries, on your machine. A self-hosted Docker Co

## 星数曲线

```mermaid
xychart-beta
    title "dorylab/dory 星数(近 12 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-15", "2026-11-16", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-30", "2026-12-05"]
    y-axis "stars" 304 --> 332
    line [308, 306, 310, 312, 314, 315, 316, 319, 327, 329, 330, 330]
```

2026-11-02 308 → 2026-12-05 330（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 mid · 依据 README sha `a21c19bec823` · [字段定义](../../DATASET.md)*
