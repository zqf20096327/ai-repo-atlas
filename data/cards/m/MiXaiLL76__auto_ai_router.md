# MiXaiLL76/auto_ai_router

⭐ 62 · Go · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/MiXaiLL76/auto_ai_router) · [官网](https://mixaill76.github.io/auto_ai_router/) · 个人维护

**面向 LLM API 的代理路由网关：负载均衡、限流与封禁保护**

Go 编写的 LLM API 代理路由器，将客户端请求路由至 OpenAI、Vertex AI、Gemini、Anthropic、Comet API 等上游及其他 Auto AI Router 实例。关键机制：按凭据轮询的多凭据负载均衡、按凭据/模型维度的 RPM/TPM 限流、错误自动封禁（fail2ban）、Prometheus 指标、全提供商 SSE 流式转发；集成 LiteLLM 数据库做消费记录与 API key 鉴权。此 fork 增加基于 Kafka/Redis 的健康检查服务集成与 Yandex Search 透传端点。提供源码构建与 Docker 两种运行方式。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多凭据轮询负载均衡与按凭据/模型的 RPM/TPM 限流
- 重复错误自动封禁上游（fail2ban）与 Prometheus 指标
- LiteLLM 数据库集成：消费记录与 API key 鉴权
- 全提供商 SSE 流式支持与环境变量凭据管理

## 适用场景

- 聚合多个 LLM API 凭据并自动分摊请求负载
- 为团队网关统一管理 API key 与消费日志
- 上游反复报错时自动封禁故障凭据/模型
- 代理转发 Yandex Cloud 搜索请求并隐藏调用方 IP

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L8: High-performance proxy router for LLM APIs with automatic load balancing, rate limiting, and fail2ban protection. Ro
> L12: - **Multi-provider support** — OpenAI, Vertex AI, Gemini, Anthropic, Comet API, Proxy chains
> L17: - **LiteLLM DB integration** — spend logging and API key authentication

## 星数曲线

```mermaid
xychart-beta
    title "MiXaiLL76/auto_ai_router 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-23", "2026-12-24"]
    y-axis "stars" 57 --> 63
    line [58, 59, 60, 61, 62, 62]
```

2026-11-25 58 → 2026-12-24 62（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `8da3066efa59` · [字段定义](../../DATASET.md)*
