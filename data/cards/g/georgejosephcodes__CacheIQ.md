# georgejosephcodes/CacheIQ

⭐ 4 · JavaScript · 推送 2026-12-28 · [GitHub](https://github.com/georgejosephcodes/CacheIQ) · [官网](https://cache-iq.vercel.app) · 个人维护

**面向开发者的 RAG 两层语义缓存基础设施**

Node.js + React 全栈 RAG 平台，核心为两层语义缓存：先查 Redis SHA-256 精确匹配（声称 p50 约 2ms），未命中再走 PostgreSQL pgvector HNSW 余弦相似度（阈值 ≥0.85），命中后回填 Redis。嵌入用本地 all-MiniLM-L6-v2（@xenova/transformers 进程内运行，零 API 费用），文档摄取经 BullMQ 异步 worker，带 kb_version 版本化失效、single-flight 防击穿、Lua 滑动窗口限流、Clerk 认证与按用户命名空间隔离。需配置 Gemini API key 与 Clerk 密钥，提供 Docker Compose 与非 Docker 两种本地启动方式及 Vercel/Render 部署蓝图。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两层缓存：Redis 精确匹配 + pgvector HNSW 语义匹配，命中后回填 Redis
- Redis SET NX 锁实现的 single-flight 并发去重，仅 leader 调用嵌入与 LLM
- 本地 384 维嵌入（Xenova/all-MiniLM-L6-v2），查询与文档摄取均零 API 成本
- kb_version 版本化失效 + BullMQ 异步摄取/批量种子/任务重试

## 适用场景

- 为已有 RAG 应用减少重复 LLM 调用与响应延迟
- 自托管一套带用户隔离的语义缓存与文档问答服务
- 研究语义缓存命中策略、防击穿与失效机制的实现细节

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L7: CacheIQ is a full-stack Node.js and React RAG platform with a two-layer semantic cache (Redis exact-match + PostgreS
> L85: |`POST`|`/api/chat`|Clerk JWT|Cache check (`EXACT` → `SEMANTIC`) → RAG retrieval → Gemini completion|

## 星数曲线

```mermaid
xychart-beta
    title "georgejosephcodes/CacheIQ 星数(近 2 点)"
    x-axis ["2026-12-30", "2026-12-31"]
    y-axis "stars" 3 --> 5
    line [4, 4]
```

2026-12-30 4 → 2026-12-31 4（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `de67fa99e50e` · [字段定义](../../DATASET.md)*
