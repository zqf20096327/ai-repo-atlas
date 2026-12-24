# MihaiBuilds/memory-vault

⭐ 68 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/MihaiBuilds/memory-vault) · [官网](https://mihaibuilds.com) · 个人维护

**AI 应用的本地自托管记忆库：Claude 经 MCP 读写记忆**

自托管的 AI 记忆持久层：以 PostgreSQL 16 + pgvector 存储决策、对话、笔记与项目上下文，提供语义+关键词混合检索（RRF）、知识图谱与记忆空间命名。Claude 经 MCP 在会话中读写记忆（recall/remember/forget 等六个工具），仪表盘可通过 LM Studio 本地 LLM 带来源聊天，另有 REST API 与 CLI。嵌入与实体抽取均 CPU 运行，无需 GPU；数据留在本机，Docker 一键部署，含删除保护设计（purge 需人工执行）。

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

- 语义+关键词混合检索与自动抽取的知识图谱
- MCP 集成：六个工具供 Claude 原生读写记忆，支持 stdio 与 HTTP 双传输
- LM Studio 本地 LLM 聊天，每条答案展示来源
- CPU-only 设计，嵌入（MiniLM）与实体抽取（spaCy）无需 GPU

## 适用场景

- 让 Claude 在多次会话间记住项目决策与上下文
- 本地自托管个人/团队记忆，数据不出机器
- 通过 REST API 给自己的 AI 应用加记忆层
- 用本地 LLM 对自己的笔记做带来源的问答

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
    x-axis ["2026-11-25", "2026-11-30", "2026-12-24"]
    y-axis "stars" 66 --> 69
    line [67, 68, 68]
```

2026-11-25 67 → 2026-12-24 68（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `0870d665ab97` · [字段定义](../../DATASET.md)*
