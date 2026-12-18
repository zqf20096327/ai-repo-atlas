# api7/aisix

⭐ 254 · Rust · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/api7/aisix) · [官网](https://api7.ai/ai-gateway) · 组织维护

**面向平台团队的 Rust 开源 LLM/AI Agent 网关**

以单个静态二进制运行的 Rust 网关，在 OpenAI、Anthropic、Gemini、Bedrock、Azure OpenAI、DeepSeek 等上游前提供统一的 OpenAI 兼容 API，支持 Anthropic Messages 双向转换、路由与故障转移（6 种策略）、集成模型、语义路由、限流、护栏、缓存、MCP/A2A 网关、入站鉴权与 Prometheus/OTLP 可观测性。配置经 resources.yaml 声明并 SIGHUP 热重载，或接 etcd 组多副本集群；无控制平面、无数据库即可运行。预算与支出上限等功能归入其商业产品 Enterprise/Cloud。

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

- 单一静态二进制，resources.yaml 热重载或 etcd 多副本
- OpenAI 与 Anthropic 两种线格式入站，五种原生适配器族出站
- MCP 网关与 A2A agent 网关、语义路由与集成 judge 模型
- 183 个端到端场景文件（496 例）覆盖现有功能

## 适用场景

- 用统一 base_url 接入多家模型供应商并切换模型不改代码
- 为 LLM 流量集中实施限流、护栏与缓存治理
- 在网关层聚合 MCP 服务器与 A2A agent 并管控访问
- 多副本集群共享限流计数与配置（etcd/Redis）

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L26: gateway puts a single, OpenAI-compatible API in front of every LLM provider — OpenAI,
> L97: - **One API, every model.** Speak the OpenAI *or* Anthropic wire format in; the gateway
> L145: - **MCP gateway** — front registered upstream MCP servers at `/mcp` with gateway-held

## 星数曲线

```mermaid
xychart-beta
    title "api7/aisix 星数(近 17 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-18"]
    y-axis "stars" 224 --> 256
    line [226, 227, 229, 230, 231, 236, 238, 239, 241, 243, 244, 247, 250, 251, 252, 254, 254]
```

2026-11-19 226 → 2026-12-18 254（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `30c2b7155eb7` · [字段定义](../../DATASET.md)*
