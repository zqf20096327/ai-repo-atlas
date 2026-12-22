# MihaiBuilds/memory-vault

⭐ 68 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/MihaiBuilds/memory-vault) · [官网](https://mihaibuilds.com) · 个人维护

**给 AI 应用与 Claude 会话提供的自托管持久记忆数据库**

以 PostgreSQL + pgvector 为核心的自托管记忆层：提供语义+关键词混合检索、自动抽取实体与关系的知识图谱、按项目划分的记忆空间，并通过 MCP 向 Claude 暴露 recall/remember/forget 等 6 个工具，使模型在会话中读写记忆。另有内置 React 仪表盘（聊天/搜索/图谱页面）、带鉴权的 REST API 与 CLI，本地 LLM 聊天走 LM Studio 且每条回答展示来源。Docker 一键部署，无 Docker 路径需 Python 3.11+ 与 PostgreSQL 16 + pgvector。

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

- MCP 集成：Claude 会话内原生平用 6 个记忆工具（recall/remember/forget 等）
- 混合检索（向量+全文+RRF）与自动抽取的知识图谱共存于单个 Postgres 库
- CPU-only 运行：sentence-transformers 嵌入与 spaCy 实体抽取均无需 GPU
- MCP 支持 stdio 与远程 HTTP（Streamable HTTP/SSE）双传输，带 token 鉴权与主机名校验

## 适用场景

- 让 Claude 在长期项目协作中记住决策与上下文，避免每次重新解释
- 通过本地 LLM 私密地检索自己的笔记与对话记录
- 为自建 AI 应用接入带来源引用的记忆后端（REST API）
- 在多项目间用记忆空间隔离不同领域的知识

## 场景标签

`知识图谱` `RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The memory database for AI applications.** Self-hosted Postgres + pgvector with hybrid search, MCP-native, and a 
> L96: - **MCP integration** — four tools (`recall`, `remember`, `forget`, `memory_status`) that Claude can use natively d
> L100: - **REST API** — integrate AI memory into any application

## 星数曲线

```mermaid
xychart-beta
    title "MihaiBuilds/memory-vault 星数(近 3 点)"
    x-axis ["2026-11-23", "2026-11-30", "2026-12-22"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-23 67 → 2026-12-22 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `6f7756ea6740` · [字段定义](../../DATASET.md)*
