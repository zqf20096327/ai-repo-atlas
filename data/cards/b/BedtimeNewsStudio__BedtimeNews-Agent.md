# BedtimeNewsStudio/BedtimeNews-Agent

⭐ 123 · Python · NOASSERTION · 推送 2026-12-23 · [GitHub](https://github.com/BedtimeNewsStudio/BedtimeNews-Agent) · [官网](https://bedtime.blog) · 组织维护 · 中文 README

**睡前消息节目文稿知识库：RAG 问答与站内阅读网站**

面向睡前消息（马前卒工作室）节目文稿的知识库项目，分文稿库与本仓库两部分：本仓库索引 BedtimeNews-Transcripts 中的文稿，运行同时提供聊天问答与站内文稿阅读的网站。基于 LangGraph、任意 OpenAI-compatible 对话/嵌入端点（默认模板用 DeepSeek 对话与 SiliconFlow Qwen3 embedding）以及 PostgreSQL + pgvector 构建，含自动查询路由、语义搜索、LLM 相关性评分、Markdown 引用修复，快照以不可变版本发布、原子切换，支持蓝绿零停机升级。部署依赖 Docker Compose 2.24.6+，仅提供纯 HTTP 8080 端口，TLS 需外部处理。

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

- 自动查询路由、语义搜索与 LLM 文档相关性评分的 Agentic RAG 流水线
- 回答附带标准化引用并跳转应用内文稿阅读器
- 知识库以不可变快照发布，原子、可回滚，Agent 15 秒内切换
- 多架构镜像发布至 GHCR，应用层支持蓝绿部署与优雅停止

## 适用场景

- 检索和提问睡前消息历年节目内容并获得带引用的回答
- 站内浏览与阅读全部节目文稿原文
- 自托管一套带增量索引与零停机升级的 RAG 问答服务

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L12: 睡前消息知识库网站：既能向智能体提问，也能在站内浏览与阅读全部节目文稿。
> L13: 问答由智能 RAG（检索增强生成）系统提供——自动路由、语义搜索、检索文稿
> L23: 睡前消息文稿库（BedtimeNews-Transcripts）中维护；本仓库（BedtimeNews-Agent）索引这些文稿，并运行同时提供聊天问答与站内文稿阅读的网站——索引到的文稿直接作为站内内容供浏览，回答中的引用也跳转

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `94733d5be438` · [字段定义](../../DATASET.md)*
