# ipiton/agent-memory-mcp

⭐ 46 · Go · MIT · 推送 2026-11-24 · [GitHub](https://github.com/ipiton/agent-memory-mcp) · 个人维护

**为编码 agent 提供持久记忆与项目文档搜索的本地 MCP server**

单个本地 MCP server，基于 SQLite，为编码 agent 提供长期记忆与项目文档检索：将决策、事实与流程记录与 ADR、runbook 等文档联合排序，命中结果附信任元数据（来源、置信度、新鲜度、owner）。内置 steward_run 清理重复/矛盾/过期条目，drift_scan 检测记忆与源文件的漂移，条目须通过 promote_to_canonical 人工确认才成为权威记录。作为 Claude Code 插件安装，或以独立 server 接入 Codex、Cursor、Gemini CLI 等客户端，可选 HTTP 模式供团队共享。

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

- 记忆与项目文档联合语义搜索，命中附带信任元数据
- steward_run 清理重复/矛盾/过期记忆并送审
- drift_scan 检测源文件变更导致的记忆漂移
- 单二进制 + SQLite 本地运行，提供团队共享 HTTP 模式

## 适用场景

- 让编码 agent 记住项目决策的原因
- 根据事故描述检索匹配的 runbook
- 团队共享一份 agent 记忆实例

## 场景标签

`Agent 记忆` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L5: Long-term memory and project-docs search for coding agents, in one local MCP server backed by SQLite.
> L30: - **Searches memory and docs together.** Decisions, facts and procedures are ranked alongside your docs, ADRs and r
> L34: - **Stays local.** One binary and SQLite. An HTTP mode is there for a shared team instance.

## 星数曲线

```mermaid
xychart-beta
    title "ipiton/agent-memory-mcp 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-08", "2026-11-15", "2026-11-21", "2026-11-30", "2026-12-06"]
    y-axis "stars" 43 --> 47
    line [44, 45, 46, 45, 46, 46]
```

2026-11-01 44 → 2026-12-06 46（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `37aef4e5d8aa` · [字段定义](../../DATASET.md)*
