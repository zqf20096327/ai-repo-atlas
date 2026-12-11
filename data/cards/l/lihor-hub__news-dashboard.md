# lihor-hub/news-dashboard

⭐ 35 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/lihor-hub/news-dashboard) · [官网](https://docs.lihor.ro/) · 个人维护

**给开发者的自托管技术新闻收件箱，带 AI 摘要与问答回顾**

自托管的新闻聚合与阅读工作台：通过 RSS/Atom、GitHub release、Hacker News/trending 及自定义抓取源集中信息源，按新鲜度与推荐分数生成 Today Feed，支持文章状态分诊、来源健康监控、搜索、阅读历史。AI 功能需配置 API key 后启用，包括个性化 briefings、文章 takeaways/context/perspectives、以及基于语料的带引用 Ask AI 问答。技术栈为 FastAPI + LangChain/LangGraph 后端与 React/TypeScript 前端，存储仅依赖 PostgreSQL（pgvector），另提供知识图谱（Neo4j）、TTS/播客音频缓存、Google Reader 兼容同步 API、Android APK，可用 Docker/Helm/Kubernetes 部署。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- RSS/Atom、GitHub release、Hacker News/trending、自定义抓取源聚合与分诊状态管理
- OpenAI-compatible embeddings 与带引用的 Ask AI 问答、文章 takeaways、个性化 briefings（需配置 AI provider）
- Google Reader 兼容同步 API，支持 NetNewsWire/Reeder 等第三方 RSS 客户端
- Docker/Helm/Kubernetes 部署，PostgreSQL+pgvector 存储，可选 Neo4j 知识图谱与 Langfuse 提示管理

## 适用场景

- 自托管集中管理我的技术信息源并每天快速分诊文章
- 对感兴趣的文章追问并获得带出处的 AI 解读
- 保留已读/收藏记录并回看搜索
- 用 NetNewsWire 等客户端通过同步 API 读取同一订阅源

## 场景标签

`文档问答` · 领域:知识与检索

## 证据(README 行号)

> L47: News Dashboard can run on your own infrastructure for privacy and control over
> L58: - OpenAI-compatible embeddings, cited Ask AI answers, article intelligence, and generated briefings when an AI prov
> L77: - API key for AI features (`FREE_LLM_API_KEY` or `OPENAI_API_KEY`)

## 星数曲线

```mermaid
xychart-beta
    title "lihor-hub/news-dashboard 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-25", "2026-11-26", "2026-12-11"]
    y-axis "stars" 34 --> 38
    line [37, 36, 35, 35]
```

2026-11-12 37 → 2026-12-11 35（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `eb7c34d2827c` · [字段定义](../../DATASET.md)*
