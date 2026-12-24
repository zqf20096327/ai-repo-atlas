# MihaiBuilds/memory-vault

⭐ 68 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MihaiBuilds/memory-vault) · [官网](https://mihaibuilds.com) · 个人维护

**给 AI 应用与 Claude 提供持久记忆层的自托管 Postgres 记忆库**

基于 PostgreSQL 16 + pgvector 的自托管记忆库，提供混合检索（向量 + 全文 + RRF）、MCP 集成、自动实体抽取的知识图谱，以及带来源展示的本地 LLM 聊天（LM Studio）。记忆以空间（namespace）组织，REST API、CLI、仪表盘与 MCP 均为同等客户端；嵌入与实体抽取默认在 CPU 上运行，无需 GPU。Docker 一键部署，迁移自动执行；无 MCP 工具可直接永久删除记忆，清空操作需人工执行命令。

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

- 混合检索：向量相似 + 关键词匹配 + RRF 融合
- MCP 六工具（recall/remember/forget/purge_forgotten 等）供 Claude 会话中读写记忆
- 知识图谱自动抽取实体与关系，spaCy 本地运行、无 LLM 调用
- 向量、全文索引与关系数据统一存于一个 Postgres，无独立向量库

## 适用场景

- 让 Claude Code / Claude Desktop 在会话间记住项目决策与上下文
- 通过本地 LLM 离线检索自己的笔记与对话记录
- 在自研应用中通过 REST API 接入 AI 记忆能力

## 场景标签

`Agent 记忆` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The memory database for AI applications.** Self-hosted Postgres + pgvector with hybrid search, MCP-native, and a 
> L110: - **MCP integration** — four tools (`recall`, `remember`, `forget`, `memory_status`) that Claude can use natively 
> L114: - **REST API** — integrate AI memory into any application

## 星数曲线

```mermaid
xychart-beta
    title "MihaiBuilds/memory-vault 星数(近 3 点)"
    x-axis ["2026-11-25", "2026-11-30", "2026-12-24"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-25 67 → 2026-12-24 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 mid · 依据 README sha `ba6660180281` · [字段定义](../../DATASET.md)*
