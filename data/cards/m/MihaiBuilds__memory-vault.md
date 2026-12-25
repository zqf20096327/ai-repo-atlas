# MihaiBuilds/memory-vault

⭐ 68 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/MihaiBuilds/memory-vault) · [官网](https://mihaibuilds.com) · 个人维护

**自托管的 AI 长期记忆数据库：Postgres+pgvector 混合检索与 MCP 集成**

以 PostgreSQL 16 + pgvector 为核心的自托管记忆存储，将对话、决策、笔记等记忆入库并支持语义+关键词混合检索；通过 MCP 向 Claude 提供 recall/remember/forget 等 7 个工具，附带 REST API、CLI、React 仪表盘和本地 LLM 聊天（回答附来源）。嵌入与实体抽取默认在 CPU 上运行（sentence-transformers 与 spaCy），无需 GPU。Docker 一键部署，v1.0 起按 semver 承诺 API/MCP/DB schema 稳定。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 集成 7 个记忆工具，Claude 会话中可直接读写记忆
- 混合检索：向量 + 全文 + RRF 融合，同一 Postgres 数据库内完成
- 本地 LLM 聊天（经 LM Studio），每个答案展示可点击的来源
- MCP 删除工具不做永久删除，purge 需用户手动执行命令

## 适用场景

- 让 Claude Code/Desktop 在会话间记住项目决策与上下文
- 用本地 LLM 离线检索自己的笔记与对话记录
- 为自己的 AI 应用接入带来源引用的记忆后端（REST API）

## 场景标签

`Agent 记忆` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The memory database for AI applications.** Self-hosted Postgres + pgvector with hybrid search, MCP-native, and a 
> L110: - **MCP integration** — four tools (`recall`, `remember`, `forget`, `memory_status`) that Claude can use natively 
> L114: - **REST API** — integrate AI memory into any application
> L127: - **Frontend-agnostic.** The dashboard is one consumer of the API, not the API itself. MCP, REST, CLI, and your ow

## 星数曲线

```mermaid
xychart-beta
    title "MihaiBuilds/memory-vault 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-25"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-26 67 → 2026-12-25 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 mid · 依据 README sha `65b9dd54a3d9` · [字段定义](../../DATASET.md)*
