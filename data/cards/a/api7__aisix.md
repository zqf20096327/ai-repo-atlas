# api7/aisix

⭐ 254 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/api7/aisix) · [官网](https://api7.ai/ai-gateway) · 组织维护 · 中文 README

**面向 LLM 与 AI Agent 的开源 Rust 网关，统一接入多家模型**

由 Apache APISIX 原作者团队以 Rust 编写的开源 AI 网关，在所有模型服务商之前提供单一 OpenAI 兼容 API。以单个静态二进制运行，通过声明式 resources.yaml 或 etcd 配置，支持 SIGHUP 热重载；内置路由与故障转移（六种策略）、限流与并发控制、护栏（关键词/PII/多家内容安全服务）、响应缓存、MCP 与 A2A 代理、入站 API key/OIDC 认证，以及 Prometheus/OTLP 等可观测性导出。同时提供商业版 Enterprise 与 Cloud 控制面。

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

- OpenAI 与 Anthropic 双线格式入口，翻译到各上游服务商
- 路由策略含 round_robin/consistent_hash/failover/least_cost/least_latency/least_busy
- MCP 网关（/mcp）与 A2A agent 网关（/a2a/:agent）
- 护栏支持 Presidio、Lakera、OpenAI Moderation、Bedrock Guardrails、Azure AI Content Safety 等

## 适用场景

- 为平台团队统一代理多家 LLM 流量并做路由与故障转移
- 对 LLM 输入输出执行内容策略与 PII 检测
- 为 MCP 服务器与 A2A agent 提供网关托管凭据与访问控制
- 多副本集群下通过 etcd 共享配置与 Redis 共享限流计数

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: **AISIX OSS** is the open-source product built around the Rust-native AISIX gateway. The
> L26: gateway puts a single, OpenAI-compatible API in front of every LLM provider — OpenAI,
> L97: - **One API, every model.** Speak the OpenAI *or* Anthropic wire format in; the gateway

## 星数曲线

```mermaid
xychart-beta
    title "api7/aisix 星数(近 18 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-17"]
    y-axis "stars" 221 --> 257
    line [224, 226, 227, 229, 230, 231, 236, 238, 239, 241, 243, 244, 247, 250, 251, 252, 254, 254]
```

2026-11-18 224 → 2026-12-17 254（+30）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `ca2743283701` · [字段定义](../../DATASET.md)*
