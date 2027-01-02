# aoci-spec/aoci-code

⭐ 3,444 · Go · NOASSERTION · 推送 2027-01-01 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 组织维护 · 中文 README

**为编码 agent 提供持久化、Git 版本化的代码库与数据库结构索引**

以 Go 编写的本地 MCP 服务器与 CLI，为编码 agent 维护一份每文件一行的代码知识索引及可选的数据库表级索引。索引以纯文本文件存于仓库内、由 Git 版本化，agent 在任务前一次性读取以获得系统全貌；MCP 服务器检测代码变更并发布待更新条目，由 agent 在任务完成后增量维护。首次建索引约每 20 万行代码耗时一小时。仅支持 MySQL 5.7.6+、PostgreSQL、MongoDB、openGauss 6.0.5 及带约束的 SQLite，不支持 MariaDB。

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

- 代码索引与数据库结构索引（MySQL/PostgreSQL/MongoDB/openGauss/SQLite）
- 索引存于仓库、Git 版本化，可 diff/审查/回滚，跨 agent 与会话复用
- MCP 服务器检测变更并驱动增量维护，含本地状态页（aoci ui）
- 本地运行：只读源码与表结构，不联网、不上传、不存储数据库凭据

## 适用场景

- 让编码 agent 在大型代码库（约 50 万行内）上直接接手开发
- 项目交接或更换 agent/会话后通过一次读取索引恢复上下文
- 非专业开发者持续迭代自己的系统
- 代码与数据库结构一起交给 agent 以获得更完整的系统认知

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L20: **Build large systems without losing the plot.** In Codex, Claude Code, Cursor, OpenCode, and similar agents, your 

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 3166 --> 3468
    line [3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335, 3341, 3343, 3381, 3397, 3406, 3412, 3418, 3422, 3429, 3430, 3440, 3443, 3443]
```

2026-12-04 3,191 → 2027-01-02 3,443（+252）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `2b6e9cdbed50` · [字段定义](../../DATASET.md)*
