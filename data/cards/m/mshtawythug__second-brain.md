# mshtawythug/second-brain

⭐ 19 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/mshtawythug/second-brain) · 个人维护

**本地优先的个人知识库 CLI：混合检索+实体图，供用户与 AI agent 查询**

基于 Postgres + pgvector 的本地知识库：将简历、会议转录、Slack、Gmail 与 Markdown 笔记摄入为可检索语料，提供 FTS 与向量混合搜索、GraphRAG 实体图、本地 LLM 摘要与引用回答（brain ask/recall）。全部运行在本地（Ollama 嵌入与 LLM，无需云 API key），通过 brain CLI、本地 web UI 或内置 brain-mcp MCP 服务器供任意 agent 查询，并支持机密文档标记与 token 预算控制。安装需 Docker 与 Python 3.11+。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合 FTS + pgvector 检索与 GraphRAG 实体图（--profile full）
- 本地 Ollama 运行，无需云端 API key；提供无模型依赖的 FTS-only 模式
- 内置 MCP 服务器，任意支持 MCP 的 agent 可查询语料
- brain ask 多跳检索生成带 [N] 引用的答案，brain recall 按预算打包段落

## 适用场景

- 把散落在 Slack/Gmail/转录/笔记里的资料统一成本地可搜索的知识库
- 让 Claude Code 等 agent 通过 MCP 直接查询我的笔记而不用粘贴上下文
- 离线环境下对个人语料做摘要、周报与关联挖掘
- 管理含机密内容的个人文档并控制 token 消耗

## 场景标签

`知识库管理` `RAG` `知识图谱` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Local, queryable knowledge base and note vault with hybrid search and an entity-graph layer — searchable by any AI c
> L12: Stores career docs, interview prep, Krisp transcripts, Slack threads, Gmail, and authored Markdown notes in Postgre
> L116: Search is reactive — you ask, the brain answers. The other half runs unprompted: `brain brief` digests what just l

## 星数曲线

```mermaid
xychart-beta
    title "mshtawythug/second-brain 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-03", "2026-12-13", "2026-12-24"]
    y-axis "stars" 16 --> 20
    line [17, 18, 19, 19]
```

2026-11-25 17 → 2026-12-24 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `273fab7e7c4c` · [字段定义](../../DATASET.md)*
