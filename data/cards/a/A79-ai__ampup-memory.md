# A79-ai/ampup-memory

⭐ 74 · Rust · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/A79-ai/ampup-memory) · [官网](https://www.ampup.ai/) · 组织维护

**为 AI agent 提供可自托管长期记忆的存储与检索服务**

面向 agent 与应用的开源长期记忆组件：按用户保存跨会话记忆，从历史运行结果中学习建议笔记（advice），在任务开始前提供给 agent；事实条目引用来源并按来源执行读取权限。数据以 Apache Iceberg 表形式存放在用户自己的 S3、Snowflake、Databricks、Google Cloud 或本地磁盘。提供 Python、TypeScript 客户端、HTTP API 与 MCP 接口，附带 Web UI（Studio）。无模型时按关键词排序，不做语义检索也不学习建议。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 从过去运行结果学习建议笔记，无需人工标注（可发送 reward 信号加权）
- 记忆以 Apache Iceberg 表存储在用户自有的 S3/Snowflake/Databricks/Google Cloud 或本地
- 每个事实引用来源并执行来源级读取权限
- 提供 Python/TypeScript/HTTP API/MCP 接入，适配 LlamaIndex、LangGraph、Claude Code 等

## 适用场景

- 为聊天应用或 agent 添加按用户隔离的跨会话记忆
- 让编码 agent（Claude Code/Codex）从过往会话中积累经验避免重复错误
- 在团队自有云存储上保存带权限控制的 agent 记忆

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: AmpUp Memory is open-source long-term memory for AI agents and apps. It remembers each user across sessions, search
> L64: - **Advice learned from outcomes.** Before each task, the agent asks for advice and gets one skill for that kind of
> L141: **Agent frameworks.** An adapter recalls before the agent answers, gives it `search_memory` and `remember_memory`

## 星数曲线

```mermaid
xychart-beta
    title "A79-ai/ampup-memory 星数(近 17 点)"
    x-axis ["2026-11-28", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-23", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 0 --> 81
    line [4, 8, 13, 28, 30, 38, 44, 48, 52, 53, 61, 67, 69, 70, 71, 72, 74]
```

2026-11-28 4 → 2026-12-27 74（+70）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `c146e4b568b8` · [字段定义](../../DATASET.md)*
