# Abolfazlrwm/docubot

⭐ 6 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/Abolfazlrwm/docubot) · [官网](https://abolfazlrwm.github.io/docubot/) · 个人维护 · 中文 README

**给开发者的 RAG 知识库后端：上传文档、流式问答、可溯源引用**

Django REST 实现的 RAG 知识库后端：上传 PDF/TXT 后经 Celery 异步抽取、按页分块并嵌入到 PostgreSQL+pgvector；检索采用向量与 Postgres 全文混合并用 RRF 融合；回答经 SSE 逐 token 流式输出，携带可回溯到文档与页码的 [n] 引用。支持按 key 限流、JWT 认证、多租户 owner 隔离、反馈与 Markdown/JSON 会话导出，附零构建演示 UI。嵌入与 LLM 通过抽象层可换 fastembed、OpenAI 兼容端点、Anthropic 或离线 fakes。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索：向量 + tsvector 全文，RRF 融合，可按请求选 mode
- SSE 流式回答与可验证的 [n] 页级引用，无来源的标记被丢弃
- API key 逐 key 限流（429 + Retry-After、X-RateLimit 头）与用量统计
- 440 个测试、96% 覆盖率，支持无 API key 的离线 fake 模式

## 适用场景

- 为团队文档搭建带出处引用的问答 API
- 需要页级引用核验的私有知识库检索服务
- 基于 API key 做脚本/CI 集成并控制调用配额

## 场景标签

`RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L3: A RAG knowledge-base backend: upload documents, ask questions, get streamed
> L8: asynchronously (extract, chunk, embed, page-aware) into PostgreSQL with
> L67: - **Provider-agnostic AI layer.** Embeddings and LLMs sit behind small

## 星数曲线

```mermaid
xychart-beta
    title "Abolfazlrwm/docubot 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-11"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-11 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `571eaac83dc5` · [字段定义](../../DATASET.md)*
