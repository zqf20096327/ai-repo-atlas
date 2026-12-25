# IgnazioDS/langgraph-fastapi-starter

⭐ 19 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/IgnazioDS/langgraph-fastapi-starter) · 个人维护

**LangGraph+FastAPI 有状态 Agent API 后端脚手架**

一个 Python 后端起始模板：将 LangGraph agent 图接入 FastAPI REST 服务，提供 API-key 认证与多租户隔离、PostgreSQL 持久化会话历史、pgvector+全文检索的文档 RAG、SSE 流式输出、Alembic 迁移、结构化日志与 pytest/Ruff/MyPy 质量门。agent 行为集中在四个文件（state/nodes/tools/graph）供替换，明确不包含 Redis、Celery、OAuth、计费与 UI。面向要把图原型转为可维护服务的 AI 工程师。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LangGraph 工具调用循环封装为 REST/SSE 端点
- pgvector 与 PostgreSQL 全文检索混合的按租户 RAG
- 可撤销 Bearer API key、admin/user 角色与租户隔离
- make eval 用已知答案对真实模型打分

## 适用场景

- 把 notebook 里的 LangGraph 原型变成带认证的 REST API
- 搭建基于自有文档的内部 RAG 助手或客服 agent 后端
- 作为 AI SaaS 的多租户后端起点

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L7: A lean, open-source, production-shaped Python backend for **LangGraph agents** with **FastAPI**, **PostgreSQL + pgve
> L17: > Built for AI engineers turning a graph prototype into a durable REST API. Keep the backend plumbing, replace four
> L90: |Model providers|OpenAI, or any OpenAI-compatible server through `OPENAI_BASE_URL`|

## 星数曲线

```mermaid
xychart-beta
    title "IgnazioDS/langgraph-fastapi-starter 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-11-29", "2026-12-03", "2026-12-13", "2026-12-22", "2026-12-24", "2026-12-25"]
    y-axis "stars" 16 --> 21
    line [17, 18, 20, 19, 18, 19, 19]
```

2026-11-26 17 → 2026-12-25 19（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `ef51a93f0793` · [字段定义](../../DATASET.md)*
