# api7/aisix

⭐ 252 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/api7/aisix) · [官网](https://api7.ai/ai-gateway) · 组织维护

**为平台团队统一代理与治理 LLM/AI agent 流量的 Rust 网关**

以 Rust 编写的 AI 网关，对外暴露单个 OpenAI 兼容（及 Anthropic Messages）API，后端接入 OpenAI、Anthropic、Gemini/Vertex、Bedrock、Azure OpenAI、DeepSeek 等提供商。核心机制包括六种路由/故障转移策略、语义路由、ensemble 模型、限流与并发控制、输入输出 guardrails、精确匹配响应缓存与 prompt 缓存、MCP/A2A 网关、API key/OIDC 入站认证与 Prometheus/OTLP 可观测性。以单静态二进制运行，声明式 resources.yaml 配置，SIGHUP 热重载或多副本集群用 etcd；预算与集中管控属商业版 Enterprise/Cloud 功能。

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

- OpenAI 与 Anthropic 两种线格式入站，翻译到任意配置的上游提供商
- 路由与故障转移六策略（加权轮询、一致性哈希、least_cost/latency/busy）
- Guardrails 支持 PII 检测、Presidio、Lakera、Bedrock Guardrails 等多后端
- MCP 服务器与 A2A agent 网关，带网关持有凭据与逐调用方访问控制

## 适用场景

- 为内部平台团队统一管理多提供商 LLM 流量与密钥
- 对 LLM 请求做限流、内容策略与 PII 红action治理
- 多副本集群共享限流计数与集中配置（etcd）
- 在前端代理 MCP 服务器与 A2A agent 并控制访问

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open-source, Rust-native AI gateway for LLMs and AI agents
> L97: - **One API, every model.** Speak the OpenAI *or* Anthropic wire format in; the gateway
> L121: - **Routing & failover** — virtual/routing models with six strategies: `round_robin`

## 星数曲线

```mermaid
xychart-beta
    title "api7/aisix 星数(近 20 点)"
    x-axis ["2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-13"]
    y-axis "stars" 217 --> 255
    line [220, 221, 222, 224, 226, 227, 229, 230, 231, 236, 238, 239, 241, 243, 244, 247, 250, 251, 252, 252]
```

2026-11-14 220 → 2026-12-13 252（+32）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `b69a5ec9020c` · [字段定义](../../DATASET.md)*
