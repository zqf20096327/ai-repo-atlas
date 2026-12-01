# aoci-spec/aoci-code

⭐ 3,125 · Go · NOASSERTION · 推送 2026-11-28 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**为编码 Agent 提供 Git 版本化代码库与数据库索引的本地 MCP 服务**

用 Go 编写的本地 MCP 服务器与 CLI，为项目维护一套纯文本、Git 版本化的代码知识索引：由模型逐文件写一行条目，记录职责、关联、公共契约与不可破坏的约束。Agent 执行任务前先读取索引，减少重复搜索与重读代码库；MCP 服务器检测代码变更并提示需更新的条目。索引存于项目内，不联网、不存凭据，只读取代码与表结构。首次建索引约每 20 万行需一小时，需配合支持 stdio MCP 的宿主使用。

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

- 每文件一行的 FRAS 索引条目，含职责/关联/契约/约束字段
- 索引随代码由 MCP 服务器自动触发增量维护
- 支持 MySQL、PostgreSQL、openGauss 6.0.5、SQLite 的表级索引
- 本地运行：只读代码与元数据，不联网、不上传、不存凭据

## 适用场景

- 让编码 Agent 接手大型既有代码库并快速了解全貌
- 多人/多 Agent/多会话切换时延续项目理解
- 将数据库表结构与代码索引一起交给 Agent

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L89: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and softw
> L20: **Build large systems without losing the plot.** In Codex, Claude Code, Cursor, OpenCode, and similar agents, your 
> L123: - A supported MCP host, such as Codex, Claude Code, Cursor, or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 27 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-01"]
    y-axis "stars" 1592 --> 3264
    line [1774, 1795, 1803, 1815, 1826, 1731, 1879, 1893, 1899, 1904, 1912, 1917, 1922, 1929, 1934, 2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3125]
```

2026-10-29 1,774 → 2026-12-01 3,125（+1,351）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `da1e089644b3` · [字段定义](../../DATASET.md)*
