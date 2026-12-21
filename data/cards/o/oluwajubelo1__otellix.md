# oluwajubelo1/otellix

⭐ 57 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/oluwajubelo1/otellix) · [官网](https://pkg.go.dev/github.com/oluwajubelo1/otellix) · 个人维护

**给 Go 开发者的 LLM 调用成本追踪与按用户预算控制库**

基于 OpenTelemetry 的 Go 库，为 LLM 调用提供实时成本核算、按用户/项目预算执行与提示分析：包装 Anthropic、OpenAI、Gemini、Ollama 的调用，将 spans 与成本指标发送到任意 OTel 后端（Jaeger、Prometheus、Grafana 等），遵循 OTel GenAI 语义约定。预算可经 Redis 在分布式集群共享，超限调用在发送前被拒绝并返回 429。提供 Gin/Echo/Fiber 中间件做身份归因、LangChainGo 回调集成及 Laravel Go 包。需 Go 1.23+，MIT 许可。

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

- 一行 SDK 中间件接入官方 OpenAI/Anthropic Go SDK，调用代码不变
- 按用户预算在调用发送前拒绝超限请求，Redis 支持分布式集群
- Agent Runs：整任务单 trace，成本/调用数限制可打断循环中的 agent
- 内置 130+ 模型价格表与 Prompt Caching 节省追踪

## 适用场景

- 为生产环境 Go 服务的 LLM 调用设置按用户预算上限
- 在 Jaeger/Prometheus/Grafana 中查看每次调用的成本与 token 指标
- 分析提示缓存带来的实际节省与更便宜模型的替换建议

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L21: - **🧩 One-Line SDK Middleware**: Already using the official OpenAI or Anthropic Go SDK? Add `option.WithMiddleware(
> L28: - **📊 Built on OpenTelemetry**: Spans and metrics go to any OpenTelemetry backend, such as Jaeger, Honeycomb, Prome

## 星数曲线

```mermaid
xychart-beta
    title "oluwajubelo1/otellix 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-06", "2026-12-21"]
    y-axis "stars" 55 --> 58
    line [56, 57, 57]
```

2026-12-05 56 → 2026-12-21 57（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `01100916e826` · [字段定义](../../DATASET.md)*
