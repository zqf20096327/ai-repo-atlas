# OtterMind/Chat2DB-CLI

⭐ 11 · Rust · Apache-2.0 · 推送 2026-10-18 · [GitHub](https://github.com/OtterMind/Chat2DB-CLI) · [官网](https://chat2db.ai) · 组织维护

**Chat2DB 官方 CLI 与 Agent Skill 工具集：管理应用、数据源、SQL 与 MCP**

Rust 编写的命令行工具，配套同仓库发布的 Chat2DB Agent Skill（支持安装到 Codex 与 Claude Code）。功能覆盖 Chat2DB Community/Pro/Local 桌面应用的安装与生命周期管理、数据源与元数据 CRUD、SQL 执行、MCP 服务启用与工具调用。所有命令支持 --json 机器可读输出，面向脚本与 agent 消费；变更类操作需 --yes 并支持 --dry-run。运行时命令要求匹配的 Chat2DB 5.3.0+ 桌面构建，版本不匹配时拒绝发送数据。Linux 下不支持桌面生命周期命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust CLI 覆盖应用生命周期、数据源元数据、SQL 与 MCP 管理
- 全命令 --json 机器可读输出，供脚本与 agent 调用
- 捆绑 Agent Skill，一条命令安装到 Codex 或 Claude Code
- 发送业务数据前校验运行时版本与能力，不匹配即失败

## 适用场景

- 在终端或脚本中管理 Chat2DB 应用与数据源
- 让编码 agent 通过 MCP 工具调用查询数据库
- CI/自动化流程中以 JSON 输出批量执行 SQL

## 场景标签

 · 领域:数据库/开发者工具

## 证据(README 行号)

> L5: Chat2DB CLI is the official command-line and agent integration toolkit for
> L14: - `skill/`: the Chat2DB Agent Skill for Codex and Claude Code.
> L133: chat2db mcp enable --edition community --json

## 星数曲线

```mermaid
xychart-beta
    title "OtterMind/Chat2DB-CLI 星数(近 3 点)"
    x-axis ["2026-12-23", "2026-12-31", "2027-01-01"]
    y-axis "stars" 9 --> 12
    line [10, 11, 11]
```

2026-12-23 10 → 2027-01-01 11（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `49927c2aa97a` · [字段定义](../../DATASET.md)*
