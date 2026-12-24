# majiayu000/litellm-rs

⭐ 131 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/majiayu000/litellm-rs) · [官网](https://docs.rs/litellm-rs) · 个人维护

**自托管 Rust LLM 网关，提供 OpenAI 兼容 API 与负载均衡**

用 Rust 编写的自托管 LLM 网关，对外提供稳定的 OpenAI 兼容 HTTP 推理接口和管理面 OpenAPI（密钥、团队、预算、路由、限流、缓存、指标、健康检查）。核心机制包括 60+ 运行时接入的 provider 目录、负载均衡与 failover 路由、熔断器配置、默认开启的 prompt-injection 防护和 SSRF 端点守卫、基于 SQL 预留账本的 API key 预算控制。同时发布可复用的 Rust kernel crate（litellm-rs）。通过 Docker、预编译二进制、Homebrew、cargo 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60+ 运行时接入 provider，另含 50+ OpenAI 兼容 provider 的 Tier 1 目录
- 负载均衡、failover、成本优化路由与熔断器配置
- 管理面 OpenAPI 覆盖 auth、keys、teams、budgets、routing、ledger
- SQL 预留账本实现 API key 生命周期预算，多网关共享余额

## 适用场景

- 自托管网关统一接入多个 LLM provider 并做负载均衡与 failover
- 为团队管理 API key、预算与限流
- 以 Rust crate 形式在应用内复用网关内核做模型调用

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A high-performance self-hosted LLM gateway with a stable
> L36: - **60+ runtime-wired providers** - OpenAI, Anthropic, AWS Bedrock, Mistral, Cloudflare, plus 50+ OpenAI-compatible
> L133: |Self-hosted HTTP gateway|Primary product. Stable inference routes follow the published OpenAPI contract; configur

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/litellm-rs 星数(近 11 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-20", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 123 --> 132
    line [124, 125, 124, 125, 126, 129, 130, 131, 130, 131, 131]
```

2026-11-25 124 → 2026-12-24 131（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `e28e8b621c2a` · [字段定义](../../DATASET.md)*
