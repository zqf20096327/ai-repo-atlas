# aoci-spec/aoci-code

⭐ 3,343 · Go · NOASSERTION · 推送 2026-12-20 · [GitHub](https://github.com/aoci-spec/aoci-code) · [官网](www.aoci.ai) · 个人维护 · 中文 README

**给编码 agent 提供代码库与数据库索引的本地 MCP 服务**

用 Go 编写的本地 MCP 服务器与 CLI，为编码 agent 维护一份随 Git 版本化的仓库索引：由模型逐文件撰写一条含职责、依赖、契约与约束的条目，agent 在每次任务前先读取索引以获取系统整体认知。索引存于项目内、随代码演进并由 MCP 服务器检测变更后触发增量维护。支持接入 Claude Code、Codex、Cursor、OpenCode 等 MCP 主机，可为 MySQL/PostgreSQL/openGauss/SQLite 建表级索引。本地运行、只读、不联网。首次索引约每 20 万行代码需一小时。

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

- Git 版本化的逐文件/逐表索引，含 FRAS 四字段与分层标签
- MCP 服务器检测代码变更并派发需更新的索引条目
- 支持代码与数据库表结构联合索引
- 本地只读运行：不联网、不上传、不存储数据库凭据

## 适用场景

- 让编码 agent 接手已有大型代码库而无需反复通读
- 换人、换 agent 或新会话时通过读索引恢复上下文
- 为项目补充数据库表级认知供 agent 一并读取

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L101: **AOCI (AI-Oriented Cognition Infrastructure)** is the method and protocol: a layer between coding agents and soft
> L103: AOCI-CODE distills what actually matters for understanding and changing a system into a dense, plain-text index th
> L135: - A supported MCP host, such as Codex, Claude Code, Cursor, or OpenCode.

## 星数曲线

```mermaid
xychart-beta
    title "aoci-spec/aoci-code 星数(近 26 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 2806 --> 3391
    line [2854, 2903, 2970, 3038, 3063, 3088, 3103, 3125, 3152, 3181, 3191, 3212, 3223, 3232, 3252, 3278, 3301, 3315, 3317, 3323, 3325, 3331, 3335, 3341, 3343, 3343]
```

2026-11-22 2,854 → 2026-12-21 3,343（+489）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `e92c85bf85d0` · [字段定义](../../DATASET.md)*
