# oluwajubelo1/otellix

⭐ 57 · Go · MIT · 推送 2026-12-05 · [GitHub](https://github.com/oluwajubelo1/otellix) · [官网](https://github.com/oluwajubelo1/otellix/blob/main/docs/laravel-go.md) · 个人维护

**面向 Go 后端的 LLM 成本追踪与用户级预算控制库**

基于 OpenTelemetry 的 Go 库，在应用层实现 LLM 调用的追踪、美元成本核算与预算执行。为 OpenAI/Anthropic 官方 SDK 提供 option.WithMiddleware 一行接入，为 LangChainGo 提供 callbacks handler，Gin/Echo/Fiber 中间件从认证或 JWT 捕获 user_id/project_id 做成本归属；预算通过 Redis 单机/Sentinel/Cluster 跨服务器共享，超限返回 429 并派发 BudgetExceeded 事件。另含 Laravel Go 包、本地开发模式与交互式演示。输出遵循 OTel 标准属性，兼容 Jaeger/Prometheus/Grafana。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行 middleware 接入 OpenAI/Anthropic 官方 Go SDK，调用方式不变
- Gin/Echo/Fiber 中间件从 auth/JWT 捕获身份，预算只约束已验证身份
- Redis 分布式预算存储，支持单机/Sentinel/Cluster
- 内置 130+ 模型价格表与 prompt caching 节省追踪

## 适用场景

- 按用户/项目追踪生产环境 LLM 调用的实时美元成本
- 给单个用户设置滚动/日/月预算并在超限时拒绝请求
- 接入 Prometheus/Grafana 查看 LLM 花费与 token 用量
- 评估 prompt caching 实际节省的开销

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Stop the LLM Bill Shock. Production-grade observability for Go backends — built on OpenTelemetry.**
> L21: - **🧩 One-Line SDK Middleware**: Already using the official OpenAI or Anthropic Go SDK? Add `option.WithMiddleware(
> L105: ## 🏗️ Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "oluwajubelo1/otellix 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-10"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-12-05 56 → 2026-12-10 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `22c4ec85272b` · [字段定义](../../DATASET.md)*
