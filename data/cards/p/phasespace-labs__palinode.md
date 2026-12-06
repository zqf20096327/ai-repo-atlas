# phasespace-labs/palinode

⭐ 46 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/phasespace-labs/palinode) · [官网](https://phasespace.co) · 个人维护

**给 coding agent 提供可审计、可更正的项目记忆服务**

Palinode 是一个本地运行的 AI agent 记忆服务：以 Markdown 文件为源头、Git 版本管理，通过 SQLite-vec 向量与 FTS5 关键词做混合检索，以 MCP server 形式供 Claude Code、Cursor、Codex 等编程代理保存与查询项目决策及其理由。提供 Web 检查器、REST API、CLI 与归档/回滚/审计工具；归档保留 Git 历史可恢复。依赖 Python 3.11+、Git 与 Ollama（bge-m3）或显式词法模式；private/restricted 标签不提供加密或认证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Markdown + Git 版本的记忆存储，支持 blame/diff/rollback 审计
- BM25 + 向量混合检索，Reciprocal Rank Fusion 合并
- 以 MCP server 接入 Claude Code、Cursor、Codex 等多种客户端
- 本地 Web 检查器可浏览记忆来源与替换历史

## 适用场景

- 让编程 agent 跨会话记住项目决策及其原因
- 发现记忆错误时追溯来源并更正或归档
- 多 IDE 共享同一份项目记忆服务

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: **Inspectable, correctable project memory for coding agents.**
> L21: Palinode runs as a local service on your machine, and your coding agent connects
> L22: to it as an MCP server. By default the agent saves and searches only by calling

## 星数曲线

```mermaid
xychart-beta
    title "phasespace-labs/palinode 星数(近 2 点)"
    x-axis ["2026-11-06", "2026-12-06"]
    y-axis "stars" 45 --> 47
    line [46, 46]
```

2026-11-06 46 → 2026-12-06 46（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `036725d29b71` · [字段定义](../../DATASET.md)*
