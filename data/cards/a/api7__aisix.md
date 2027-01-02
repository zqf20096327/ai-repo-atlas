# api7/aisix

⭐ 258 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/api7/aisix) · [官网](https://api7.ai/ai-gateway) · 组织维护

**面向平台团队的 Rust LLM 网关：统一 API 管理多模型流量**

以单二进制形式运行的 Rust 网关，在 OpenAI、Anthropic、Gemini/Vertex、Bedrock、Azure OpenAI、DeepSeek 等上游模型前提供统一的 OpenAI 兼容 API，并在中间层实现路由与故障转移、限流、护栏、缓存、可观测性等治理能力。配置通过单个 resources.yaml 声明并支持 SIGHUP 热重载，多副本集群可改用 etcd。开源版为 Apache-2.0，无控制面板；商业版 AISIX Enterprise/Cloud 提供集中管理、预算、审计与仪表盘。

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

- 统一 OpenAI 兼容 API，通过五类原生适配器桥接多种上游协议
- 六种路由策略（round_robin/consistent_hash/failover/least_cost/least_latency/least_busy）与集成模型、语义路由
- MCP 网关与 A2A agent 网关：代理 MCP 服务器与 A2A agent 并改写端点
- 声明式 resources.yaml 配置，SIGHUP 热重载或 etcd 集群模式

## 适用场景

- 为平台团队提供模型流量的统一路由、限流与护栏控制点
- 在不改代码的情况下让 OpenAI 或 Claude SDK 切换底层模型
- 代理并治理 MCP 服务器与 A2A agent 的访问

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L25: **AISIX OSS** is the open-source product built around the Rust-native AISIX gateway. The
> L29: traffic, with first-class SSE streaming and low gateway overhead.
> L101: - **One API, every model.** Speak the OpenAI *or* Anthropic wire format in; the gateway

## 星数曲线

```mermaid
xychart-beta
    title "api7/aisix 星数(近 12 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 243 --> 260
    line [244, 247, 250, 251, 252, 254, 255, 256, 258, 259, 258, 258]
```

2026-12-04 244 → 2027-01-02 258（+14）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `e132879cec5f` · [字段定义](../../DATASET.md)*
