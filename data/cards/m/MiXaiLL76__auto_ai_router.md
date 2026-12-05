# MiXaiLL76/auto_ai_router

⭐ 61 · Go · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/MiXaiLL76/auto_ai_router) · [官网](https://mixaill76.github.io/auto_ai_router/) · 个人维护

**为开发者路由 LLM API 请求的代理网关，提供负载均衡与限流**

Go 编写的 LLM API 代理路由器：将请求路由到 OpenAI、Vertex AI、Gemini AI Studio、Anthropic、Comet API 等上游及其他 Auto AI Router 实例。关键机制包括按模型多凭证的轮询负载均衡、每凭证/每模型的 RPM/TPM 限流、基于重复错误的自动封禁（fail2ban）、Prometheus 指标、SSE 流式转发，以及与 LiteLLM DB 集成实现消费记录与 API key 认证。此 fork 另含独立的健康检查服务（Kafka/Redis）与 Yandex 搜索透传端点。通过源码构建或 Docker 镜像运行。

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

- 多上游路由：OpenAI、Vertex AI、Gemini、Anthropic、Comet API、代理链
- 每凭证/每模型的 RPM/TPM 限流与轮询负载均衡
- 重复错误自动封禁上游凭证，支持 Prometheus 指标
- LiteLLM DB 集成：消费记录与 API key 认证

## 适用场景

- 为团队聚合多个 LLM API 凭证并自动分流请求
- 按模型和凭证维度限流并监控请求延迟
- 上游反复报错时自动剔除凭证保持服务可用

## 场景标签

`模型网关` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L8: High-performance proxy router for LLM APIs with automatic load balancing, rate limiting, and fail2ban protection. Ro
> L12: - **Multi-provider support** — OpenAI, Vertex AI, Gemini, Anthropic, Comet API, Proxy chains
> L14: - **Rate limiting** — per-credential and per-model RPM/TPM controls

## 星数曲线

```mermaid
xychart-beta
    title "MiXaiLL76/auto_ai_router 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-13", "2026-11-26", "2026-11-29", "2026-12-03", "2026-12-05"]
    y-axis "stars" 53 --> 62
    line [55, 54, 57, 58, 59, 60, 61, 61]
```

2026-11-02 55 → 2026-12-05 61（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4cdf0a30a4c6` · [字段定义](../../DATASET.md)*
