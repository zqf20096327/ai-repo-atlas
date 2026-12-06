# oluwajubelo1/otellix

⭐ 57 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/oluwajubelo1/otellix) · [官网](https://github.com/oluwajubelo1/otellix/blob/main/docs/laravel-go.md) · 个人维护

**Go 后端的 LLM 成本追踪与每用户预算控制库**

基于 OpenTelemetry 的 Go 语言 LLM 可观测性库：对 OpenAI/Anthropic SDK 调用加一行中间件即可追踪、计价与预算控制，通过 Gin/Echo/Fiber 中间件自动归因 user_id/project_id，经 Redis 实现分布式预算执行，超限返回 429；提供 Laravel Go 包、LangChainGo callbacks 集成、本地开发模式与 OTel 标准属性（token 数、缓存命中、llm.cost_usd）。内置 130+ 模型价格表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 官方 SDK 一行中间件接入，调用方式不变
- 经 Redis/Sentinel/Cluster 的分布式每用户预算，超限返回 429
- Gin/Echo/Fiber 中间件自动身份归因，防伪造 user_id 绕过预算
- 内置 130+ 模型价格表与 prompt caching 省费追踪

## 适用场景

- 为生产 Go 后端按用户追踪并限制 LLM 花费
- 防止 prompt 循环或大用户造成的账单失控
- 用 Grafana/Prometheus/Jaeger 查看 LLM 成本遥测

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L17: **Otellix is different.** It brings real-time cost enforcement to the application layer.
> L21: - **🧩 One-Line SDK Middleware**: Already using the official OpenAI or Anthropic Go SDK? Add `option.WithMiddleware(
> L27: - **📊 Standard-Compliant (OTel)**: 100% OTel compliant. Works with Jaeger, Honeycomb, Prometheus, and Grafana.

## 星数曲线

```mermaid
xychart-beta
    title "oluwajubelo1/otellix 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 55 --> 58
    line [56, 57]
```

2026-12-05 56 → 2026-12-06 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `f3149f1840f7` · [字段定义](../../DATASET.md)*
