# MihaiBuilds/memory-vault

⭐ 68 · Python · MIT · 推送 2026-11-30 · [GitHub](https://github.com/MihaiBuilds/memory-vault) · [官网](https://mihaibuilds.com) · 个人维护

**给 AI 应用的自托管记忆库：混合检索+知识图谱+MCP**

基于 PostgreSQL 16 + pgvector 的本地优先记忆存储层，用单库同时承载向量嵌入、全文索引与关系数据，提供语义+关键词混合检索（RRF 融合）、自动实体抽取的知识图谱、多命名空间记忆空间。通过 MCP 向 Claude Desktop/Claude Code 暴露 6 个读写工具，另提供 REST API、React 仪表盘与经 LM Studio 的本地 LLM 问答（答案附来源）。CPU 即可运行嵌入与实体抽取，支持 Docker 一键部署或 uv/pip 源码安装，远程 MCP 支持 SSE 与 Streamable HTTP 双传输并带 token 鉴权与主机名校验。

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

- 单 Postgres 库承载向量、全文与关系数据，无需独立向量库
- MCP 集成：recall/remember/forget/purge_forgotten/move_memory/memory_status 六工具
- 本地 LLM 问答（LM Studio）每条答案显示可点击的来源记忆
- 远程 MCP 支持 SSE 与 Streamable HTTP，默认关闭、带 token 与主机白名单

## 适用场景

- 让 Claude 在会话中记住并召回项目决策与上下文
- 自托管存储个人笔记与对话记忆并用本地 LLM 检索问答
- 通过 REST API 为自己的 AI 应用接入持久记忆层

## 场景标签

`知识图谱` `RAG` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L11: **The memory database for AI applications.** Self-hosted Postgres + pgvector with hybrid search, MCP-native, and a 
> L96: - **MCP integration** — four tools (`recall`, `remember`, `forget`, `memory_status`) that Claude can use natively d
> L100: - **REST API** — integrate AI memory into any application

## 星数曲线

```mermaid
xychart-beta
    title "MihaiBuilds/memory-vault 星数(近 4 点)"
    x-axis ["2026-11-02", "2026-11-08", "2026-11-30", "2026-12-05"]
    y-axis "stars" 64 --> 69
    line [65, 67, 68, 68]
```

2026-11-02 65 → 2026-12-05 68（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `4e76e11cf92a` · [字段定义](../../DATASET.md)*
