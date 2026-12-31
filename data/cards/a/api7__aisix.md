# api7/aisix

⭐ 259 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/api7/aisix) · [官网](https://api7.ai/ai-gateway) · 组织维护

**为接入多个 LLM 提供商的开发者提供统一 OpenAI 兼容 API 的 AI 网关**

Rust 编写的开源 AI 网关，以单个二进制运行，在 OpenAI、Anthropic、Gemini/Vertex、Bedrock、Azure OpenAI、DeepSeek 等 LLM 提供商前提供统一入口。客户端使用 OpenAI 或 Anthropic 线格式，网关负责翻译并路由到上游。内置路由与故障转移（含语义路由、ensemble 模型）、限流与并发控制、护栏（关键词/PII/多家内容安全服务）、响应缓存、MCP 与 A2A agent 网关、入站认证与可观测性导出。配置通过 resources.yaml 声明式热加载或 etcd 集群共享；预算与消费上限等属于商业版 Enterprise/Cloud 功能。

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

- 统一 OpenAI 兼容 API 接入多提供商，支持 OpenAI 与 Anthropic 两种线格式入站
- 六种路由策略与 ensemble/语义路由，SSE 流式与工具调用支持
- MCP 网关（/mcp）与 A2A agent 网关（/a2a），代理上游服务器与 agent
- 声明式 resources.yaml 热加载或 etcd 多副本集群，单二进制无数据库运行

## 适用场景

- 为平台团队统一管理多 LLM 流量的路由、限流与鉴权
- 在多提供商间做故障转移与成本/延迟优化路由
- 为内部调用方代理 MCP 服务器与 A2A agent 并集中管控凭证
- 接入企业级内容护栏（PII 脱敏、内容审核）与可观测性导出

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: ### The open-source, Rust-native AI gateway for LLMs and AI agents
> L5: **One OpenAI-compatible API in front of every model.** Route, govern, secure, cache, and
> L26: gateway puts a single, OpenAI-compatible API in front of every LLM provider — OpenAI,

## 星数曲线

```mermaid
xychart-beta
    title "api7/aisix 星数(近 11 点)"
    x-axis ["2026-12-02", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-22", "2026-12-23", "2026-12-30", "2026-12-31"]
    y-axis "stars" 242 --> 260
    line [243, 244, 247, 250, 251, 252, 254, 255, 256, 258, 259]
```

2026-12-02 243 → 2026-12-31 259（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-30 · 置信度 high · 依据 README sha `7e7466ef6a97` · [字段定义](../../DATASET.md)*
