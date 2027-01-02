# ipiton/agent-memory-mcp

⭐ 48 · Go · MIT · 推送 2026-12-30 · [GitHub](https://github.com/ipiton/agent-memory-mcp) · 个人维护

**为编码 agent 提供带语义检索的持久化记忆的本地 MCP server**

一个基于 SQLite 的本地 MCP server，为编码 agent 提供长期记忆与项目文档检索：决策、事实、流程与 ADR、runbook 一起被排序检索，每条命中附带可信度元信息（来源、置信度、新鲜度）。内置 steward_run 清理重复与过时条目，drift_scan 检测记忆对应源文件的变更，条目需通过 promote_to_canonical 才成为权威记录。以单个二进制运行，支持共享团队 HTTP 模式；提供 Claude Code 插件安装与面向 Codex/Cursor 等多 agent 的独立安装方式，独立模式需要一个 embedding provider。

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

- 记忆与项目文档（ADR/runbook）联合语义检索，命中附带可信度标注
- steward_run 清理重复/冲突/过时条目，风险条目进入审查队列
- drift_scan 检测记忆所源自文件的变更或消失
- promote_to_canonical 机制要求人工确认，agent 无法自行认定权威笔记

## 适用场景

- 让编码 agent 记住架构决策的原因并在后续会话中检索
- 事故排查时检索匹配的 runbook
- 团队共享一个记忆实例供多个 agent 使用

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: Long-term memory and project-docs search for coding agents, in one local MCP server backed by SQLite.
> L34: - **Stays local.** One binary and SQLite. An HTTP mode is there for a shared team instance.

## 星数曲线

```mermaid
xychart-beta
    title "ipiton/agent-memory-mcp 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-15", "2026-12-19", "2027-01-02"]
    y-axis "stars" 45 --> 49
    line [46, 47, 48, 48]
```

2026-12-03 46 → 2027-01-02 48（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `d15d8c55219b` · [字段定义](../../DATASET.md)*
