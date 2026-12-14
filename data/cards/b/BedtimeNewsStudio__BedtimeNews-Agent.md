# BedtimeNewsStudio/BedtimeNews-Agent

⭐ 131 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/BedtimeNewsStudio/BedtimeNews-Agent) · [官网](https://bedtime.blog) · 组织维护 · 中文 README

**睡前消息节目文稿知识库问答网站与 RAG 服务**

索引睡前消息节目文稿（原文存于独立仓库），运行一个同时提供聊天问答与站内文稿阅读的网站。问答由 Agentic RAG 系统提供：自动查询路由、语义搜索、LLM 相关性评分、检索文稿作为上下文并生成 Markdown 引用。索引以不可变快照发布，支持原子切换与回滚；部署基于 LangGraph、任意 OpenAI-compatible 端点与 PostgreSQL + pgvector，Docker Compose 一键启动，仅提供 HTTP 8080 不含 TLS。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 自动查询路由、语义搜索与 LLM 文档相关性评分的 RAG 流水线
- 不可变快照式索引发布，Agent 15 秒内原子切换、无需重启
- 回答附 Markdown 引用，链接跳转站内文稿阅读器
- 蓝绿部署与零停机升级，数据/应用两层分离

## 适用场景

- 检索和浏览睡前消息节目文稿并提问
- 自托管一套带引用溯源的 RAG 问答站
- 需要可回滚增量索引的知识库运维场景

## 场景标签

`RAG` `文档问答` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L13: 问答由智能 RAG（检索增强生成）系统提供——自动路由、语义搜索、检索文稿
> L43: - **Agent**：基于 LangGraph 的智能 RAG 服务

## 星数曲线

```mermaid
xychart-beta
    title "BedtimeNewsStudio/BedtimeNews-Agent 星数(近 9 点)"
    x-axis ["2026-11-06", "2026-11-08", "2026-11-10", "2026-11-13", "2026-11-26", "2026-11-28", "2026-12-03", "2026-12-13", "2026-12-14"]
    y-axis "stars" 120 --> 132
    line [121, 124, 125, 126, 127, 128, 129, 131, 131]
```

2026-11-06 121 → 2026-12-14 131（+10）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `956ed0b4745f` · [字段定义](../../DATASET.md)*
