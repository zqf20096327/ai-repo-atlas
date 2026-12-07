# aoci-spec/aoci-code

⭐ 3,232 · Go · NOASSERTION · 推送 2026-12-05 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**给编码 agent 提供持久化、Git 版本化的代码库与数据库知识索引**

用 Go 编写的本地 MCP 服务器与 CLI，为编码 agent 维护一个持久、Git 版本化的项目索引：由模型逐文件撰写条目，记录文件职责、关联依赖、公共契约与不可破坏约束，agent 在任务开始前一次性读取索引，减少每次重复检索代码。首次构建约每 20 万行需一小时，之后 MCP 服务器检测变更并让 agent 增量维护索引。支持 MySQL/PostgreSQL 及带约束的 openGauss/SQLite 的表级数据库索引。仅本地运行，不联网、不存储凭据，索引随项目经 Git 管理。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 逐文件条目索引：职责、关联代码、公共契约与约束，agent 一次读取覆盖全系统
- 索引存于仓库内并由 Git 版本化，跨 agent、跨会话、跨交接复用
- MCP 服务器自动检测变更并驱动索引增量维护
- 支持 MySQL/PostgreSQL/openGauss/SQLite 的表级数据库索引

## 适用场景

- 让 agent 接手数十万行的既有代码库并继续开发
- 项目换人、换 agent 或新开会话时快速恢复对系统的理解
- 将代码与数据库结构知识一并交给 agent

## 场景标签

`Agent 记忆` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L89: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and softw
> L5: **A persistent, Git-versioned map of your entire codebase — written by your coding agent, governed by a local MCP se
> L50: **Have a database? Index it too.** MySQL and PostgreSQL are supported, and openGauss 6.0.5 and SQLite with constrai

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 1581 --> 3382
    line [1731, 1879, 1893, 1899, 1904, 1912, 1917, 1922, 1929, 1934, 2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232]
```

2026-11-07 1,731 → 2026-12-07 3,232（+1,501）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `058ef16eb835` · [字段定义](../../DATASET.md)*
