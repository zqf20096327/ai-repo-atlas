# BedtimeNewsStudio/BedtimeNews-Agent

⭐ 130 · Python · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/BedtimeNewsStudio/BedtimeNews-Agent) · [官网](https://bedtime.blog) · 组织维护 · 中文 README

**睡前消息节目文稿知识库：RAG 问答与站内阅读网站**

马前卒工作室睡前消息节目文稿的知识库应用：以 LangGraph 构建 Agentic RAG 服务，索引另一仓库维护的文稿原文，提供聊天问答与站内文稿浏览。机制包括自动查询路由、语义搜索、LLM 相关性评分、Markdown 引用与引用修复；文档索引以不可变快照发布，Agent 可在 15 秒内无重启切换，支持蓝绿部署零停机升级。整栈通过 Docker Compose 部署，需自备 OpenAI-compatible 生成与嵌入端点的 API 密钥，仅提供纯 HTTP、TLS 由外部处理。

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

- 基于 LangGraph 的 Agentic RAG：自动路由、语义搜索、LLM 相关性评分
- 文稿快照不可变发布，Agent 无需重启即可切换并支持回滚
- 蓝绿部署零停机升级，提供 /healthz 与 /readyz 端点
- 前端 /robots.txt 声明禁止 ClaudeBot 抓取（响应 De-Claude 运动）

## 适用场景

- 向睡前消息节目文稿提问并查看引用原文
- 在站内浏览与检索全部节目文稿
- 自托管一个带引用溯源的 RAG 问答站点

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L12: 睡前消息知识库网站：既能向智能体提问，也能在站内浏览与阅读全部节目文稿。
> L13: 问答由智能 RAG（检索增强生成）系统提供——自动路由、语义搜索、检索文稿
> L23: 睡前消息文稿库（BedtimeNews-Transcripts）中维护；本仓库（BedtimeNews-Agent）索引这些文稿，并运行同时提供聊天问答与站内文稿阅读的网站——索引到的文稿直接作为站内内容供浏览，回答中的引用也跳转

## 星数曲线

```mermaid
xychart-beta
    title "BedtimeNewsStudio/BedtimeNews-Agent 星数(近 12 点)"
    x-axis ["2026-11-19", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-13", "2026-12-16", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 116 --> 132
    line [126, 127, 128, 129, 131, 121, 117, 119, 120, 123, 126, 130]
```

2026-11-19 126 → 2026-12-26 130（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `adef6148c343` · [字段定义](../../DATASET.md)*
