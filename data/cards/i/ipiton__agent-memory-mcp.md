# ipiton/agent-memory-mcp

⭐ 48 · Go · MIT · 推送 2026-12-13 · [GitHub](https://github.com/ipiton/agent-memory-mcp) · 个人维护

**给编码 Agent 提供持久记忆与文档语义检索的本地 MCP server**

以 Go 编写的单二进制 MCP server，用 SQLite 为编码 Agent 提供长期记忆：将决策、事实、流程与项目文档（ADR、runbook）合并排序检索，每条命中附带可信度元数据（来源、confidence、freshness、owner）。内置 steward_run 清理重复/矛盾/过期记忆项，drift_scan 检测源文件变更导致的记忆漂移，条目需经 promote_to_canonical 人工确认才生效。默认本地运行，另提供团队共享的 HTTP 模式；接入需指定一个 embedding provider（独立服务器模式下）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记忆与项目文档联合语义检索，命中附带可信度元数据
- steward_run 记忆清理与 drift_scan 源文件漂移检测
- promote_to_canonical 机制要求人工确认，Agent 不能自证笔记
- 单二进制 + SQLite 本地运行，支持 HTTP 共享模式

## 适用场景

- 让 Claude Code/Codex 等 Agent 记住架构决策的原因
- 事故时让 Agent 检索匹配的 runbook
- 团队共享一份记忆实例供多人协作

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L5: Long-term memory and project-docs search for coding agents, in one local MCP server backed by SQLite.
> L11: **Claude Code.** Nothing else to set up: no service, no model, one local database per project. Details.
> L17: **Codex, Cursor, Gemini CLI, OpenCode, VS Code, Windsurf, or Claude Code without the plugin.** A standalone server,

## 星数曲线

```mermaid
xychart-beta
    title "ipiton/agent-memory-mcp 星数(近 5 点)"
    x-axis ["2026-11-21", "2026-11-30", "2026-12-15", "2026-12-19", "2026-12-20"]
    y-axis "stars" 44 --> 49
    line [45, 46, 47, 48, 48]
```

2026-11-21 45 → 2026-12-20 48（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `2b1e0c7e1488` · [字段定义](../../DATASET.md)*
