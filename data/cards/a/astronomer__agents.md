# astronomer/agents

⭐ 473 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/astronomer/agents) · [官网](https://astronomer.io) · 组织维护

**面向数据工程师的 Airflow AI agent 工具集**

由 Astronomer 维护的数据工程 AI agent 工具集：包含 Airflow 的 MCP 服务器（通过 astro-airflow-mcp 运行，本地 uvx 方式）、托管 Astro MCP 端点、`af` 命令行工具，以及一组扩展 AI 编码 agent 能力的技能。技能覆盖数据仓库分析、血缘追踪、DAG 编写/测试/调试/部署、dbt 集成与 Airflow 2→3 迁移。技能兼容 25+ AI 编码工具；Astro MCP 无法修改 Astro 设置及读取 Airflow 连接/变量配置。Apache 2.0 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供 Airflow MCP 服务器（支持 Airflow 2.x/3.x REST API，uvx 本地运行）与托管 Astro MCP 端点
- 技能兼容 25+ AI 编码 agent，包括 Claude Code、Cursor、VS Code、Windsurf、Cline
- 数据工程技能集：仓库 schema 发现、SQL 分析、血缘追踪、DAG 编写/测试/调试/迁移
- Claude Code 插件打包技能、hooks 与托管 Astro MCP 为单一可安装包

## 适用场景

- 在终端或 AI 编码工具中管理、触发和调试 Airflow DAG
- 对失败运行发起 AI 根因调查并读取任务日志
- 用 SQL 技能查询数据仓库、做表画像与新鲜度检查
- 将 dbt Core 项目作为 Airflow DAG 运行

## 场景标签

`工作流自动化` `数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L3: AI agent tooling for data engineering workflows. Includes an MCP server for Airflow, setup for the hosted Astro MCP,
> L24: **Skills:** Works with 25+ AI coding agents including Claude Code, Cursor, VS Code (GitHub Copilot), Windsurf, Clin
> L146: |**Airflow** (optional install)|Full Airflow REST API integration via astro-airflow-mcp: DAG management, triggerin

## 星数曲线

```mermaid
xychart-beta
    title "astronomer/agents 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-13", "2026-12-15", "2026-12-17", "2026-12-22", "2026-12-24", "2026-12-26", "2026-12-27", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 464 --> 475
    line [465, 466, 467, 468, 469, 470, 471, 472, 473, 474, 472, 473]
```

2026-12-03 465 → 2027-01-01 473（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `a13dc0c2c34e` · [字段定义](../../DATASET.md)*
