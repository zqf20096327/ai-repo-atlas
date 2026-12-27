# MihaiBuilds/memory-vault

⭐ 68 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MihaiBuilds/memory-vault) · [官网](https://mihaibuilds.com) · 个人维护

**给 AI 应用/会话提供持久化记忆的自托管 Postgres 记忆库**

基于 PostgreSQL 16 + pgvector 的本地优先记忆存储系统：以语义+关键词混合检索（RRF）存取决策、对话、笔记等项目上下文，通过 MCP 向 Claude 提供 recall/remember/forget 等 7 个工具，附带 React 仪表盘（Chat/Search/Graph/Ingest）、REST API 与基于 LM Studio 本地模型的带出处聊天。默认 CPU-only，嵌入用 sentence-transformers、实体抽取用 spaCy，无需 GPU。Docker 一键部署，数据留在本机；软件永久删除需手动执行 purge 命令，MCP 工具不做硬删。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MCP 集成 7 个工具，Claude 可在会话中读写记忆
- 语义+关键词混合检索，向量与全文索引同库存储
- 知识图谱：spaCy 自动抽取实体与关系（CPU、无 LLM 调用）
- 本地 LLM 聊天（LM Studio），每条回答附可点击出处

## 适用场景

- 让 Claude 跨会话记住项目决策与上下文
- 自托管保存个人/团队记忆并做混合检索
- 用本地模型离线问答自己的记忆库并核验出处
- 通过 REST API 给自己的 AI 工具接入记忆能力

## 场景标签

`Agent 记忆` `知识库管理` `知识图谱` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The memory database for AI applications.** Self-hosted Postgres + pgvector with hybrid search, MCP-native, and a 
> L15: Memory Vault is the persistent layer underneath. It stores what you want your AI to remember — decisions, conversat
> L110: - **MCP integration** — four tools (`recall`, `remember`, `forget`, `memory_status`) that Claude can use natively 
> L144: Memory Vault exposes seven tools via the Model Context Protocol so Claude can read and write memories during any c

## 星数曲线

```mermaid
xychart-beta
    title "MihaiBuilds/memory-vault 星数(近 3 点)"
    x-axis ["2026-11-28", "2026-11-30", "2026-12-27"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-28 67 → 2026-12-27 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `e613131c7342` · [字段定义](../../DATASET.md)*
