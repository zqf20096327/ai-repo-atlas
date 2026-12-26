# emmanuelmassawe/Enterprises-Rag-Platform

⭐ 6 · Python · 推送 2026-12-23 · [GitHub](https://github.com/emmanuelmassawe/Enterprises-Rag-Platform) · [官网](https://enterprises-rag-platform.vercel.app) · 个人维护

**面向企业的多租户 RAG 问答与 LLMOps 网关平台**

提供多租户文档问答服务：FastAPI 后端配合 PostgreSQL 行级租户隔离、哈希 API-key 认证、Redis 限流与摄取任务队列，支持私有 PDF 摄取、混合检索、带引用的受控回答生成、SSE 流式输出与评测工具链；配套 Next.js 前端工作台（Google OIDC 登录、英/斯瓦希里语界面、角色门控管理页）。通过 Docker Compose 本地运行，附 Render/Grafana Terraform 部署配置，声明已部署于 Render + Vercel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多租户隔离：Postgres RLS + 哈希 API-key 认证 + Redis 分布式限流
- 私有 PDF 摄取、混合检索与带引用的受控回答
- Next.js BFF 前端：Google OIDC 登录、流式聊天、角色门控管理
- Make 工具链覆盖测试、安全审计、红队冒烟、压测与评测；CI 门控

## 适用场景

- 搭建企业内部多租户文档问答服务
- 按租户隔离知识库并管理摄取队列
- 本地运行 Grafana/Prometheus 观测面板监控 API

## 场景标签

`文档问答` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: Foundation for a multi-tenant document question-answering service. The current implementation provides FastAPI, Post
> L13: The `web/` application is a Next.js App Router workspace in English and Swahili. It includes Google sign-in, stream

## 星数曲线

```mermaid
xychart-beta
    title "emmanuelmassawe/Enterprises-Rag-Platform 星数(近 4 点)"
    x-axis ["2026-12-20", "2026-12-21", "2026-12-22", "2026-12-26"]
    y-axis "stars" 2 --> 7
    line [3, 5, 6, 6]
```

2026-12-20 3 → 2026-12-26 6（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ce3c0568e00b` · [字段定义](../../DATASET.md)*
