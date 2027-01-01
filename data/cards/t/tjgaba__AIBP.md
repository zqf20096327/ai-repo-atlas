# tjgaba/AIBP

⭐ 21 · Rust · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/tjgaba/AIBP) · 组织维护 · 中文 README

**为团队提供统一 LLM/Agent 流量的 Rust 网关与控制平面**

以单个 Rust 静态二进制运行的 AI 网关：在 OpenAI 或 Anthropic 兼容 API 后面接入 OpenAI、Anthropic、Bedrock、Vertex、Azure OpenAI、DeepSeek 等上游，提供路由与故障转移（六种策略）、速率与并发限制、护栏（关键词/PII/外部审核服务）、精确匹配缓存、MCP 与 A2A 网关、入站认证（API key/OIDC/JWT）和可观测性导出。配置用声明式 resources.yaml，SIGHUP 热重载，集群模式可接 etcd。Apache-2.0 许可，另有商业版 Enterprise/Cloud 控制平面。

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

- 单一 OpenAI 兼容 API 前置多家模型提供商，支持双向协议转换
- 路由与故障转移：round_robin/consistent_hash/failover/least_cost 等 6 种策略
- MCP 网关与 A2A agent 网关，含按调用方的工具访问控制
- 声明式 resources.yaml 配置，SIGHUP 原子热重载，etcd 支持多副本集群

## 适用场景

- 为企业内部多个 LLM 应用提供统一的 API 网关入口
- 给平台团队集中管理模型路由、限流与内容护栏
- 在前端代理注册的 MCP 服务器并控制各调用方的工具访问
- 导出请求级遥测到 Prometheus/Langfuse/Datadog 等系统

## 场景标签

`模型网关` `LLM 可观测性` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open-source, Rust-native AI gateway for LLMs and AI agents
> L25: **AIBP OSS** is the open-source product built around the Rust-native AIBP gateway. The
> L28: endpoint. It gives platform teams one place to route, govern, secure, and observe LLM

## 星数曲线

```mermaid
xychart-beta
    title "tjgaba/AIBP 星数(近 2 点)"
    x-axis ["2026-12-30", "2027-01-01"]
    y-axis "stars" 20 --> 22
    line [21, 21]
```

2026-12-30 21 → 2027-01-01 21（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `0cf9642b500e` · [字段定义](../../DATASET.md)*
