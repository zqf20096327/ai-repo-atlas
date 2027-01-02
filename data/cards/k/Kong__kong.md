# Kong/kong

⭐ 44,599 · Lua · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/Kong/kong) · [官网](https://konghq.com/install/) · 组织维护

**面向企业的 API 与 LLM/MCP 流量网关**

Kong Gateway 是一个云原生、平台无关的 API/LLM/MCP 网关，通过插件扩展提供代理、路由、负载均衡、健康检查、认证鉴权等功能，作为编排微服务、常规 API 流量及 agentic LLM/MCP 流量的中心层。AI 能力包括跨多家 LLM 提供商的 Universal LLM API、语义安全、语义路由、MCP 流量治理与可观测性等 60+ AI 特性。原生支持 Kubernetes Ingress，提供 RESTful Admin API 与声明式无数据库部署、混合部署（控制面/数据面分离）。安装支持 docker-compose、多种发行版及云托管版 Kong Konnect。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 4.2 天,年发版 3,335 位贡献者
- 涨星:近 1 天 **+3**(自 20261016 起算)
- 平台:WEB · 协议:MCP

## 能力要点

- Universal LLM API 路由多家 LLM 提供商（OpenAI、Anthropic、Gemini、Bedrock、Azure AI 等）
- MCP 流量治理、安全与可观测性，支持从任意 RESTful API 自动生成 MCP
- 60+ AI 特性：AI 可观测性、语义安全与缓存、语义路由
- DB-less 声明式部署与控制面/数据面分离的混合部署

## 适用场景

- 为组织内微服务和 API 提供统一网关、认证与限流
- 将多个 LLM 提供商接入统一路由层并做缓存与可观测性
- 在 Kubernetes 中以 Ingress Controller 方式暴露服务
- 对 agentic/MCP 流量做安全治理与监控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: Kong or Kong Gateway is a cloud-native, platform-agnostic, scalable **API 𖧹 LLM 𖧹 MCP** Gateway distinguished for it
> L57: - Universal LLM API to route across multiple providers like OpenAI, Anthropic, GCP Gemini, AWS Bedrock, Azure AI, D

## 星数曲线

```mermaid
xychart-beta
    title "Kong/kong 星数(近 27 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 44425 --> 44612
    line [44440, 44446, 44450, 44456, 44462, 44475, 44476, 44473, 44477, 44479, 44485, 44494, 44502, 44507, 44511, 44517, 44529, 44534, 44537, 44544, 44548, 44553, 44561, 44578, 44586, 44597, 44597]
```

2026-12-04 44,440 → 2027-01-02 44,597（+157）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `50257a500857` · [字段定义](../../DATASET.md)*
