# majiayu000/litellm-rs

⭐ 131 · Rust · MIT · 推送 2026-12-19 · [GitHub](https://github.com/majiayu000/litellm-rs) · [官网](https://docs.rs/litellm-rs) · 个人维护

**自托管 Rust LLM 网关：统一接入 60+ 提供商并负载均衡**

以 Rust 编写的自托管 LLM 网关，对外提供 OpenAI 兼容 HTTP 推理接口，内置负载均衡、failover、成本优化路由、认证、密钥与团队预算账本、速率限制、确定性缓存、prompt-injection 防护与指标/健康端点。核心 crate 可作为可复用 Rust 内核（LLMClient/UnifiedRouter）嵌入应用。README 附与 LiteLLM proxy 的同机基准数据及复现方法，并注明该结果仅针对该工作负载、非通用加速声明。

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

- 60+ runtime-wired 提供商，含 50+ OpenAI 兼容目录
- OpenAI 兼容推理契约与 admin 控制 plane 双 OpenAPI
- 负载均衡、failover、熔断与可配置回退
- SQL 预留账本实现跨网关共享的密钥预算

## 适用场景

- 自托管统一接入多家 LLM 提供商并做负载均衡
- 为多团队下发带预算与速率限制的 API 密钥
- 以 Rust crate 形式在应用内嵌入 LLM 路由内核

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L3: A high-performance self-hosted LLM gateway with a stable
> L36: - **60+ runtime-wired providers** - OpenAI, Anthropic, AWS Bedrock, Mistral, Cloudflare, plus 50+ OpenAI-compatible
> L133: |Self-hosted HTTP gateway|Primary product. Stable inference routes follow the published OpenAPI contract; configur

## 星数曲线

```mermaid
xychart-beta
    title "majiayu000/litellm-rs 星数(近 8 点)"
    x-axis ["2026-11-20", "2026-11-28", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 123 --> 131
    line [124, 125, 124, 125, 126, 129, 130, 130]
```

2026-11-20 124 → 2026-12-19 130（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `db11ecccf59d` · [字段定义](../../DATASET.md)*
