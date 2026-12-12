# Abolfazlrwm/NexusHub

⭐ 6 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/Abolfazlrwm/NexusHub) · [官网](https://nexushub-docs.vercel.app) · 个人维护

**自托管 AI agent 平台：构建、运行与追踪 agent，含 FastAPI 网关**

开源自托管 agent 平台，当前为 Alpha 阶段：main 分支已提供 nexusagent 运行时（工具调用、记忆、流式、追踪、重试）、FastAPI 网关（agent CRUD、SSE 聊天、API-key 鉴权、限流、运行分析、Prometheus 指标）以及 Docker/docker compose 部署（SQLite 或 PostgreSQL）。RAG 管线、Redis 任务队列、评测引擎与 Next.js 控制台均在路线图中尚未实现，README 明确警告不可作为成品部署。面向希望在自有基础设施上运行并追踪 agent 的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 每次运行存储完整的逐步模型/工具调用追踪（token、延迟）
- FastAPI 网关：SSE 流式聊天、API-key 鉴权、每 key 限流、运行统计
- 引擎 nexusagent 支持任意 OpenAI 兼容端点（OpenRouter、vLLM、LM Studio、Ollama）
- Docker 镜像与 docker compose 自托管，Alembic 版本化迁移

## 适用场景

- 在自有服务器上自托管 agent 网关并按 API key 管理调用
- 查看 agent 每一步模型/工具调用的追踪与延迟统计
- 基于 OpenAI 兼容端点开发与调试 agent 运行时

## 场景标签

`Agent 框架` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L31: NexusHub is an open-source, **self-hosted platform for building, running and managing AI agents** — think Dify or L
> L33: It is built on one core idea: **you cannot ship an agent you cannot measure.** Every run is traced — every model ca

## 星数曲线

```mermaid
xychart-beta
    title "Abolfazlrwm/NexusHub 星数(近 2 点)"
    x-axis ["2026-12-10", "2026-12-12"]
    y-axis "stars" 5 --> 7
    line [6, 6]
```

2026-12-10 6 → 2026-12-12 6（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-10 · 置信度 high · 依据 README sha `b03461d41644` · [字段定义](../../DATASET.md)*
