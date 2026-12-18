# aoci-spec/aoci-code

⭐ 3,341 · Go · NOASSERTION · 推送 2026-12-18 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 个人维护 · 中文 README

**给编码 agent 提供持久化代码库与数据库结构索引的本地 MCP 服务器**

以 Go 编写的本地 MCP 服务器与 CLI，为编码 agent 维护一份 Git 版本化的代码库索引：每文件一行记录职责、关联依赖、公共契约与不可破坏约束，数据库可另建表级索引。agent 在任务前一次性读取索引，减少重复检索；MCP 服务器检测代码变更并指示更新条目，索引随代码演进。首次建索引约每 20 万行耗时一小时。仅本地运行、只读源码与表结构、不联网、不存凭据。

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

- Git 版本化的每文件一行索引（F/R/A/S 字段），agent 一次读取掌握全系统
- 支持 MySQL、PostgreSQL、openGauss 6.0.5、SQLite 的表级数据库索引
- MCP 服务器检测代码变更并指示 agent 增量维护索引
- 本地运行：只读、不联网、凭据仅以环境变量名引用

## 适用场景

- 让编码 agent 在大型代码库中接手开发而不丢失全局认知
- 项目换人、换 agent 或新会话时通过索引快速恢复上下文
- 让 agent 同时理解代码与数据库表结构

## 场景标签

`编码 Agent` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L103: AOCI-CODE distills what actually matters for understanding and changing a system into a dense, plain-text index th
> L135: - A supported MCP host, such as Codex, Claude Code, Cursor, or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18"]
    y-axis "stars" 1985 --> 3457
    line [2107, 2599, 2780, 2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335]
```

2026-11-19 2,107 → 2026-12-18 3,335（+1,228）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `5c3f7ec40e37` · [字段定义](../../DATASET.md)*
