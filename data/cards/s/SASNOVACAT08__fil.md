# SASNOVACAT08/fil

⭐ 3 · Rust · MIT · 推送 2026-11-30 · [GitHub](https://github.com/SASNOVACAT08/fil) · 个人维护

**为 LLM agent 设计的版本控制工具：多 agent 并行共享一套历史**

以 Rust 编写的命令行版本控制工具，面向并行运行的多个 LLM agent：每个 agent 一个工作区、无锁提交、conflict 作为数据返回（land 命令始终完成并以退出码标识冲突）、任何操作可 undo、输出为稳定的制表符文本并全量支持 --json。提供路径声明机制、密钥防火墙、不可变 release、按风险排序的 review、本地 web UI，以及供 Claude Code、Cursor 等 MCP 客户端接入的 MCP server。可从 git 仓库导入/导出历史。README 声明当前为原型，存储格式可能变更。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 每个 agent 一个工作区，无锁并发提交，land 自动 rebase 与三方合并
- 冲突作为数据返回（exit code 2），任何操作可 fil undo
- fil mcp 提供 MCP server，供 Claude Code、Cursor 等接入
- fil why 可追溯每行的意图与 agent transcript

## 适用场景

- 多个 coding agent 并行开发同一仓库且共享历史
- 为 agent 提供机器可读（--json）的版本控制输出
- 把现有 git 仓库历史导入并由 agent 管理

## 场景标签

 · 领域:开发者工具/版本控制

## 证据(README 行号)

> L3:  Version control for LLM agents. Dozens of agents in parallel, one history.
> L38: - **`fil mcp`**: an MCP server for Claude Code, Cursor and others.

## 星数曲线

```mermaid
xychart-beta
    title "SASNOVACAT08/fil 星数(近 2 点)"
    x-axis ["2026-12-02", "2026-12-04"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-02 3 → 2026-12-04 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `cc57a29b3fc8` · [字段定义](../../DATASET.md)*
