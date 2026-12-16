# aoci-spec/aoci-code

⭐ 3,331 · Go · NOASSERTION · 推送 2026-12-13 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**为编码 agent 提供持久化、Git 版本化的代码库与数据库索引**

以 Go 编写的本地 MCP 服务器与 CLI，在仓库内维护一套纯文本索引：模型为每个文件和表各写一条记录，描述职责、关联、公共契约与不可破坏的约束，agent 在执行任务前先读索引以获取系统全貌。索引随 Git 版本管理，MCP 服务器检测代码变更并触发条目更新。支持为 MySQL/PostgreSQL/openGauss/SQLite 构建表级索引。本地运行、只读源码、不联网、不存储数据库凭据；首次建索引约每 20 万行耗时一小时。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每文件一条 FRAS 条目的纯文本索引，存于仓库内并由 Git 版本管理
- MCP 服务器检测代码变更并驱动 agent 增量维护索引
- 支持 MySQL/PostgreSQL/openGauss/SQLite 的表级数据库索引
- 本地运行：只读源码与表结构，不联网、不存储凭据

## 适用场景

- 让编码 agent 在每次任务前快速掌握整个代码库，避免重复检索
- 接手已有大型代码库时让 agent 一步建立系统认知
- 项目换人、换 agent 或新开会话时通过索引恢复上下文
- 为带数据库的项目同时建立代码与表结构认知

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L20: **Build large systems without losing the plot.** In Codex, Claude Code, Cursor, OpenCode, and similar agents, your 

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1790 --> 3464
    line [1929, 1934, 2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325]
```

2026-11-17 1,929 → 2026-12-16 3,325（+1,396）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 high · 依据 README sha `aa97ee5144ef` · [字段定义](../../DATASET.md)*
