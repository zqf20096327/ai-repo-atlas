# BedtimeNewsStudio/BedtimeNews-Agent

⭐ 126 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/BedtimeNewsStudio/BedtimeNews-Agent) · [官网](https://bedtime.blog) · 组织维护 · 中文 README

**睡前消息节目文稿知识库，提供 RAG 问答与站内阅读**

为「睡前消息」视频节目文稿构建的知识库系统：Indexer 对文稿做 embedding 并以不可变快照发布到 PostgreSQL+pgvector，Agent 基于 LangGraph 的智能 RAG 流水线回答提问——含自动查询路由、语义搜索、LLM 相关性评分与 Markdown 引用。附带静态网页界面，可聊天也可浏览站内全部文稿，引用跳转到应用内阅读器。部署依赖 Docker Compose 与任意 OpenAI-compatible 的对话/嵌入端点 API 密钥；仅提供 HTTP 8080，不做 TLS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动查询路由、语义搜索与基于 LLM 的文档相关性评分
- 不可变快照发布机制：原子、可回滚，Agent 无需重启切换
- 检索文稿作为上下文并生成带引用修复的 Markdown 引用
- 蓝绿部署与零停机升级方案（GHCR 多架构镜像）

## 适用场景

- 向智能体提问并获取带文稿引用的回答
- 站内浏览和检索睡前消息全部节目文稿
- 自托管部署一个基于自己文稿库的 RAG 问答站点

## 场景标签

`聊天机器人` `RAG` `文档问答` · 领域:对话与助手

## 证据(README 行号)

> L12: 睡前消息知识库网站：既能向智能体提问，也能在站内浏览与阅读全部节目文稿。
> L23: 睡前消息文稿库（BedtimeNews-Transcripts）中维护；本仓库（BedtimeNews-Agent）索引这些文稿，并运行同时提供聊天问答与站内文稿阅读的网站——索引到的文稿直接作为站内内容供浏览，回答中的引用也跳转
> L43: - **Agent**：基于 LangGraph 的智能 RAG 服务

## 星数曲线

```mermaid
xychart-beta
    title "BedtimeNewsStudio/BedtimeNews-Agent 星数(近 10 点)"
    x-axis ["2026-11-17", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 116 --> 132
    line [126, 127, 128, 129, 131, 121, 117, 119, 120, 123]
```

2026-11-17 126 → 2026-12-24 123（-3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `d9cb3ca35c92` · [字段定义](../../DATASET.md)*
