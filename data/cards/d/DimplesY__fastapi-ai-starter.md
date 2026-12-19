# DimplesY/fastapi-ai-starter

⭐ 34 · Python · 推送 2026-12-14 · [GitHub](https://github.com/DimplesY/fastapi-ai-starter) · 个人维护 · 中文 README

**面向 AI Web 应用的生产级 FastAPI 项目模板**

FastAPI 项目脚手架，集成 SQLModel 异步数据栈、JWT 双令牌认证（刷新令牌轮换与失效）、OpenAI 兼容 LLM 对话端点（SSE 流式与非流式，含 usage 计量与成本护栏）、Celery 任务、PostgreSQL/pgvector 与 Redis。自带数据库迁移解耦、健康探针与指标端点、可选 OTLP 追踪、多阶段非 root Docker 镜像及 CI 门槛。对话设计为无状态，历史持久化与 RAG 留给业务扩展；未配置 LLM API Key 时 chat 返回 503。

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

- OpenAI 兼容 LLM 客户端，换 provider 只改 base_url，支持 SSE 流式
- JWT 双令牌认证：刷新令牌落库轮换，token_version 支持全设备登出
- 迁移与应用解耦：migrate 服务执行迁移，版本不一致拒绝启动
- 内置 /healthz /readyz /metrics 与可选 OTLP 追踪，CI 含 80% 覆盖率门槛

## 适用场景

- 快速搭建带认证与 LLM 对话的 AI Web 应用后端
- 需要生产级 FastAPI 工程结构（迁移、可观测性、CI）的团队起步
- 基于 Celery + Redis 处理异步任务的应用开发

## 场景标签

 · 领域:Web 开发/LLM 应用脚手架

## 证据(README 行号)

> L5: 面向 AI Web 应用的生产级 FastAPI 模板：异步 SQLModel 栈、JWT 双令牌认证、OpenAI 兼容的 LLM 对话（流式 / 非流式）、Celery 任务、PostgreSQL/pgvector + Redi
> L15: - **LLM 对话**：OpenAI 兼容客户端（换 provider 只改 base_url），非流式 + SSE 流式，usage 计量与成本护栏

## 星数曲线

```mermaid
xychart-beta
    title "DimplesY/fastapi-ai-starter 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-20 34 → 2026-12-19 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `0c85d29af10b` · [字段定义](../../DATASET.md)*
