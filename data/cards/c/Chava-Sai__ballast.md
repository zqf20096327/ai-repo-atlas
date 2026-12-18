# Chava-Sai/ballast

⭐ 3 · Python · 推送 2026-12-11 · [GitHub](https://github.com/Chava-Sai/ballast) · 个人维护

**LLM 应用的自愈可靠性网关：配额感知、逐句核验、SLO 金丝雀发布**

自研的配额感知 LLM 网关，读取 Groq 的限流响应头并从首个 429 学习隐藏限额，按问题复杂度在 20B/120B 模型间路由，支持熔断与故障转移到任意 OpenAI 兼容 provider；RAG 采用混合检索与 RRF 融合，本地校验器逐句核对引用；带 SLO 多窗口燃烧率告警、贝叶斯金丝雀发布与自动回滚，全部决策以 OpenTelemetry 追踪记录。控制室基于 Next.js 提供 3D 可视化。以 make 命令本地运行，无 key 时用模拟器。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 读取限流响应头并从首个 429 学习配额，路由 20B/120B 模型
- 本地校验器逐句核对引用，零模型调用成本
- SLO 燃烧率告警、金丝雀发布与自动回滚的闭环控制
- OpenTelemetry 全链路追踪，Prometheus/Grafana 与影子计费

## 适用场景

- 在 Groq 免费额度上服务更多请求而不触发 429
- 为 RAG 应用拦截无依据的回答并自动验证引用
- 以金丝雀方式发布提示词并在劣化时自动回滚
- 追踪每个 LLM 请求的延迟、成本与决策依据

## 场景标签

`LLM 可观测性` `RAG` `模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L56: |**Quota-aware gateway** (no proxy library)|Reads Groq's `x-ratelimit-*` headers on every call, learns the limits t
> L59: |**Closed control loop**|SLOs with multi-window burn-rate alerts, Bayesian canary rollouts with automatic rollback,
> L63: |**OpenAI-compatible API**|`/v1/chat/completions` with virtual keys, per-key rate limits and budgets, so any app ca

## 星数曲线

```mermaid
xychart-beta
    title "Chava-Sai/ballast 星数(近 2 点)"
    x-axis ["2026-12-14", "2026-12-18"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-14 3 → 2026-12-18 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `9c48000da87e` · [字段定义](../../DATASET.md)*
