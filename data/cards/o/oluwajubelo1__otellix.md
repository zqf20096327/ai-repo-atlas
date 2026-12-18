# oluwajubelo1/otellix

⭐ 57 · Go · MIT · 推送 2026-12-15 · [GitHub](https://github.com/oluwajubelo1/otellix) · [官网](https://pkg.go.dev/github.com/oluwajubelo1/otellix) · 个人维护

**Go 的 LLM 成本追踪与按用户预算控制库**

面向 Go 开发者的 LLM 调用成本追踪与预算管理包，基于 OpenTelemetry 记录 span 与指标（含 GenAI 语义约定与 llm.* 双命名）。提供官方 OpenAI/Anthropic SDK 的中间件选项、LangChainGo 回调处理器、Gin/Echo/Fiber 的用户归属中间件，以及 Laravel Go 集成包。支持经 Redis 的分布式预算执行，超限请求返回 429；内置 130+ 模型价格表，可计算提示缓存节省与支出预测。需 Go 1.23+。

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

- 一行式 SDK 中间件为现有 OpenAI/Anthropic Go SDK 调用加上追踪与预算
- 基于验证身份的按用户预算，经 Redis/Sentinel/Cluster 跨服务器共享，超限返回 429
- Gin/Echo/Fiber 中间件自动归属 user_id/project_id，防止伪造身份绕过预算
- 记录 OpenTelemetry GenAI 语义约定并兼容原 llm.* 指标名

## 适用场景

- 生产环境按用户限额控制 LLM 调用费用
- 把 LLM 成本指标接入 Grafana/Prometheus 等 OTel 后端
- 统计提示缓存实际节省的金额
- Laravel Go 应用中按登录用户计费并查看支出排名

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L3: **Stop the LLM Bill Shock. Cost tracking and per-user budgets for LLM calls in Go, built on OpenTelemetry.**
> L21: - **🧩 One-Line SDK Middleware**: Already using the official OpenAI or Anthropic Go SDK? Add `option.WithMiddleware(
> L110: ## 🏗️ Supported Providers

## 星数曲线

```mermaid
xychart-beta
    title "oluwajubelo1/otellix 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-18"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-12-05 56 → 2026-12-18 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 mid · 依据 README sha `79ced9b9fc78` · [字段定义](../../DATASET.md)*
