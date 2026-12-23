# BedtimeNewsStudio/BedtimeNews-Agent

⭐ 120 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/BedtimeNewsStudio/BedtimeNews-Agent) · [官网](https://bedtime.blog) · 组织维护 · 中文 README

**睡前消息节目文稿的 RAG 问答与站内阅读网站**

索引睡前消息视频节目文稿并提供聊天问答与站内文稿阅读的网站，问答由智能 RAG 系统提供，含自动查询路由、语义搜索、LLM 相关性评分与 Markdown 引用。架构为 LangGraph Agent + 文档 embedding 流水线 + PostgreSQL/pgvector，以不可变快照发布索引、支持原子切换与蓝绿部署。通过 Docker Compose 部署，需自备 OpenAI-compatible 的生成与嵌入端点 API 密钥。文稿原文由另一仓库维护。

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

- 自动查询路由、查询优化与语义搜索的智能 RAG 问答
- 引用跳转应用内阅读器，回答关联文稿原文
- 不可变快照索引发布：原子、可回滚，Agent 15 秒内切换新快照
- 蓝绿零停机升级与数据层/应用层分离部署

## 适用场景

- 检索和提问睡前消息节目的历史内容
- 自托管一个带引用溯源的文稿问答站
- 参考其 RAG 快照发布与蓝绿部署方案

## 场景标签

`聊天机器人` `RAG` `语义搜索` · 领域:对话与助手

## 证据(README 行号)

> L12: 睡前消息知识库网站：既能向智能体提问，也能在站内浏览与阅读全部节目文稿。
> L23: 睡前消息文稿库（BedtimeNews-Transcripts）中维护；本仓库（BedtimeNews-Agent）索引这些文稿，并运行同时提供聊天问答与站内文稿阅读的网站——索引到的文稿直接作为站内内容供浏览，回答中的引用也跳转
> L43: - **Agent**：基于 LangGraph 的智能 RAG 服务

## 星数曲线

```mermaid
xychart-beta
    title "BedtimeNewsStudio/BedtimeNews-Agent 星数(近 9 点)"
    x-axis ["2026-11-16", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23"]
    y-axis "stars" 116 --> 132
    line [126, 127, 128, 129, 131, 121, 117, 119, 120]
```

2026-11-16 126 → 2026-12-23 120（-6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `72c580bcde4d` · [字段定义](../../DATASET.md)*
