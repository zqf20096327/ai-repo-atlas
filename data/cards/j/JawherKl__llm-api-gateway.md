# JawherKl/llm-api-gateway

⭐ 79 · Go · 推送 2026-12-13 · [GitHub](https://github.com/JawherKl/llm-api-gateway) · [官网](https://medium.com/@jawherkl/unified-llm-api-gateway-one-api-to-rule-them-all-f9c585d20923) · 个人维护

**为开发者聚合多家 LLM API 的 Go 网关：统一端点+缓存+限流**

用 Go/Gin 编写的 LLM API 网关，将 OpenAI、Hugging Face、Groq、Anthropic、Gemini、OpenRouter 等后端聚合为单一 /query 端点，各 provider 由独立微服务适配器封装。内置 Redis 结果缓存（prompt+参数作键）、基于 Redis 的每键限流、API key/JWT 认证、JSON 结构化日志与 Prometheus 指标，提供 Docker Compose 与 Kubernetes 清单部署，并附 NestJS 管理后台。用量计费、追踪、多 provider 扇出、流式等能力标注为计划中。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单一 /query 端点聚合多家 LLM 后端，各 provider 独立适配器微服务
- Redis 结果缓存与每键限流（跨实例共享）
- API key/JWT 认证与 Prometheus 指标端点
- 提供 Docker Compose 与 Kubernetes 部署清单

## 适用场景

- 为应用提供统一入口接入多家 LLM 服务
- 对 LLM 调用做统一缓存、限流与监控
- 在 Kubernetes 上部署多后端 LLM 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Unified LLM API Gateway** is a scalable, extensible platform that aggregates and normalises calls to multiple LLM
> L14: It provides a unified API with built-in caching, rate limiting, authentication, logging, metrics, and production-re

## 星数曲线

```mermaid
xychart-beta
    title "JawherKl/llm-api-gateway 星数(近 7 点)"
    x-axis ["2026-11-26", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-20"]
    y-axis "stars" 24 --> 84
    line [29, 36, 54, 56, 71, 79, 79]
```

2026-11-26 29 → 2026-12-20 79（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `d4133791e61f` · [字段定义](../../DATASET.md)*
