# MihaiBuilds/memory-vault

⭐ 68 · Python · MIT · 推送 2026-12-27 · [GitHub](https://github.com/MihaiBuilds/memory-vault) · [官网](https://mihaibuilds.com) · 个人维护

**为 AI 应用提供自托管持久记忆库：混合检索+MCP+知识图谱**

基于 PostgreSQL + pgvector 的自托管记忆层，存储决策、对话、笔记等项目上下文，提供语义+关键词混合检索（RRF 融合）。通过 MCP 暴露 recall/remember/forget 等 7 个工具供 Claude 在会话中读写记忆；另有本地 LLM 聊天（LM Studio，答案带来源）、React 仪表盘、REST API、CLI 四种客户端。嵌入与实体抽取均在 CPU 运行（sentence-transformers + spaCy），无 GPU 要求。纯删除操作被有意限制为两步确认以防 agent 误删。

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

- MCP 集成 7 个工具，Claude 会话中原生读写记忆
- 单一 Postgres 库内实现向量+全文+关系数据，混合检索
- 知识图谱自动抽取实体与关系，memory spaces 命名空间隔离
- CPU-only 默认运行，数据留在本地自托管

## 适用场景

- 让 Claude 跨会话记住项目决策与已解决问题
- 通过本地 LLM 私有地检索自己的记忆库并核验来源
- 为自己的 AI 应用通过 REST API 接入记忆能力
- 按项目/领域用 memory spaces 分区管理笔记与上下文

## 场景标签

`知识图谱` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The memory database for AI applications.** Self-hosted Postgres + pgvector with hybrid search, MCP-native, and a 
> L110: - **MCP integration** — four tools (`recall`, `remember`, `forget`, `memory_status`) that Claude can use natively 
> L114: - **REST API** — integrate AI memory into any application

## 星数曲线

```mermaid
xychart-beta
    title "MihaiBuilds/memory-vault 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-28"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-29 67 → 2026-12-28 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 mid · 依据 README sha `a866ca25c74f` · [字段定义](../../DATASET.md)*
