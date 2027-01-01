# api7/aisix

⭐ 258 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/api7/aisix) · [官网](https://api7.ai/ai-gateway) · 组织维护

**面向平台团队的 Rust LLM/AI agent 网关，统一代理各模型厂商**

以单个二进制运行的 Rust 原生 AI 网关，在 OpenAI、Anthropic、Gemini/Vertex、Bedrock、Azure OpenAI、DeepSeek 等上游前提供统一的 OpenAI 兼容 API。功能覆盖路由与故障转移、限流、护栏、缓存、入站认证（API key/OIDC/JWT）、MCP 与 A2A 网关及可观测性导出。配置通过 resources.yaml 声明式管理，SIGHUP 热重载，或接 etcd 做多副本集群；商业控制面为独立的 Enterprise/Cloud 产品。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五类原生适配器：openai/anthropic/bedrock/vertex/azure-openai
- 六种路由策略与 ensemble 模型（多模型并发+judge 合成）
- MCP 网关与 A2A agent 网关，含网关持有的凭据管理
- 护栏支持关键词/PII/Presidio/Lakera/Bedrock Guardrails 等

## 适用场景

- 用统一的 OpenAI 兼容端点接入多个模型厂商并按策略路由
- 为 LLM 流量集中配置限流、护栏与响应缓存
- 在网关层代理 MCP 服务器与 A2A agent 并管控访问
- 导出 Prometheus 指标与 OTLP 追踪做流量观测

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L5: **One OpenAI-compatible API in front of every model.** Route, govern, secure, cache, and
> L26: gateway puts a single, OpenAI-compatible API in front of every LLM provider — OpenAI,
> L101: - **One API, every model.** Speak the OpenAI *or* Anthropic wire format in; the gateway

## 星数曲线

```mermaid
xychart-beta
    title "api7/aisix 星数(近 12 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01"]
    y-axis "stars" 242 --> 260
    line [243, 244, 247, 250, 251, 252, 254, 255, 256, 258, 259, 258]
```

2026-12-03 243 → 2027-01-01 258（+15）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `880f5037dc1b` · [字段定义](../../DATASET.md)*
