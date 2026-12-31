# A79-ai/ampup-memory

⭐ 80 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/A79-ai/ampup-memory) · [官网](https://www.ampup.ai/) · 组织维护

**为 AI agent 提供可自托管的长期记忆库，存于自有存储**

AmpUp Memory 是面向 AI agent 与应用的开源长期记忆层：跨会话记住每个用户、搜索团队知识，并从既往运行中提炼建议（advice）供后续任务使用。事实条目带来源引用与逐条读取权限；数据以 Apache Iceberg 表形式存于用户自己的 S3、Snowflake、Databricks、Google Cloud 或本机。提供 Python/TypeScript 客户端、HTTP API 与 MCP 入口，配 LlamaIndex、LangGraph、OpenAI Agents SDK 等适配器，带 Web UI（Studio）。限制：无模型时仅按关键词排序，不做语义检索也不学习建议；pre-1.0，发布频繁需固定版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 记忆以 Apache Iceberg 表存于用户自有存储或本机
- 从既往运行结果学习建议笔记，注入后续会话
- 事实带来源引用并执行来源级读取权限
- MCP 单命令接入 Claude Code/Cursor，支持 Python/TS/HTTP

## 适用场景

- 让编码 agent 从过去会话的错误中学习，避免重复走弯路
- 为多用户应用提供跨会话的按用户隔离记忆
- 团队共享记忆且数据保留在自己的云存储中

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L12: AmpUp Memory is open-source long-term memory for AI agents and apps. It remembers each user across sessions, search
> L147: **Agent frameworks.** An adapter recalls before the agent answers, gives it `search_memory` and `remember_memory`
> L79: - **Storage you own.** Everything is kept as Apache Iceberg tables, in a catalog and bucket you run, or on your

## 星数曲线

```mermaid
xychart-beta
    title "A79-ai/ampup-memory 星数(近 20 点)"
    x-axis ["2026-12-02", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 0 --> 87
    line [4, 8, 13, 28, 30, 38, 44, 48, 52, 53, 61, 67, 69, 70, 71, 72, 74, 75, 78, 80]
```

2026-12-02 4 → 2026-12-31 80（+76）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 mid · 依据 README sha `f3d88fe5953a` · [字段定义](../../DATASET.md)*
