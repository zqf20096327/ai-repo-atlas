# JawherKl/llm-api-gateway

⭐ 90 · Go · 推送 2026-12-25 · [GitHub](https://github.com/JawherKl/llm-api-gateway) · [官网](https://medium.com/@jawherkl/unified-llm-api-gateway-one-api-to-rule-them-all-f9c585d20923) · 个人维护

**统一网关：一个 API 接入多家 LLM，带缓存限流监控**

用 Go 编写的 LLM API 网关，将 OpenAI、Hugging Face、Groq、Anthropic、Gemini、OpenRouter 等后端的调用聚合归一为单一 /query 端点。每个 provider 由独立微服务适配器封装；Redis 提供结果缓存（prompt+参数为键）与跨实例令牌桶限流；支持 API key/JWT 认证、JSON 结构化日志、Prometheus 指标，以及 Docker Compose/K8s 部署清单，附 NestJS 管理面板。用量计费、流式输出、模型回退等仍在规划阶段。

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

- 单一 /query 端点统一接入 OpenAI、Hugging Face、Groq、Anthropic、Gemini、OpenRouter
- Redis 结果缓存与按 key 的限流
- 每 provider 独立微服务适配器架构
- Docker/K8s 部署清单与 Prometheus 指标、管理面板

## 适用场景

- 为应用提供统一的 LLM 调用入口，屏蔽多家 provider 差异
- 用 Redis 缓存与限流控制 LLM 调用成本与配额
- 以 Docker/K8s 部署带监控的生产环境 LLM 网关

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L13: **Unified LLM API Gateway** is a scalable, extensible platform that aggregates and normalises calls to multiple LLM
> L27: - **LLM Adapters (microservices):**

## 星数曲线

```mermaid
xychart-beta
    title "JawherKl/llm-api-gateway 星数(近 8 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-12", "2026-12-18", "2026-12-28", "2026-12-30"]
    y-axis "stars" 23 --> 96
    line [29, 36, 54, 56, 71, 79, 90, 90]
```

2026-12-01 29 → 2026-12-30 90（+61）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `7bcddef450c8` · [字段定义](../../DATASET.md)*
