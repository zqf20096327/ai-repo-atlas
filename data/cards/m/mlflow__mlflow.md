# mlflow/mlflow

⭐ 30,255 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/mlflow/mlflow) · [官网](https://mlflow.org) · 组织维护

**面向 AI 工程团队的开源实验追踪与 LLM 可观测平台**

MLflow 提供覆盖 ML 全生命周期的平台能力：实验追踪、模型评估、模型注册与部署管理，面向 agents/LLM 应用提供基于 OpenTelemetry 的 tracing、50+ 内置指标与 LLM judge 的系统化评估、prompt 版本管理与优化，以及 OpenAI 兼容接口的 AI Gateway（路由、限流、回退、凭据管理）。支持 Python/TypeScript/Java 等语言，对 60+ 框架提供一行代码自动 tracing。可自托管于本地、Docker/Kubernetes 或云平台，也以托管服务形式存在于 Databricks 等环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 33,447 位贡献者
- 涨星:近 1 天 **+17**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 基于 OpenTelemetry 的 LLM/agent tracing，支持任意 provider 与 agent 框架
- 50+ 内置评估指标与 LLM judge，支持自定义指标
- AI Gateway：OpenAI 兼容统一网关，含限流、回退、guardrails 与 A/B 流量切分
- 60+ 框架一行代码自动 tracing，实验追踪/模型注册/部署全生命周期管理

## 适用场景

- 为 LLM 应用和 agent 记录生产环境 trace，监控质量、成本与安全
- 对 prompt 和模型做系统化评估并跟踪指标回归
- 团队协作管理实验、模型版本与部署
- 通过统一网关管理多个 LLM provider 的访问与成本

## 场景标签

`LLM 可观测性` `模型评测` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L7: MLflow is the largest open source **AI engineering platform for agents, LLMs, and ML models**. MLflow enables teams 
> L74: MLflow provides everything you need to build, debug, evaluate, and deploy production-quality LLM applications and A
> L107:  Unified API gateway for all LLM providers. Route requests, manage rate limits, handle fallbacks, and control cost

## 星数曲线

```mermaid
xychart-beta
    title "mlflow/mlflow 星数(近 27 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 28857 --> 30382
    line [28984, 28999, 29006, 29020, 29039, 29054, 29067, 29091, 29097, 29108, 29135, 29163, 29185, 29197, 29208, 29218, 29236, 29244, 29273, 29292, 29297, 29305, 29322, 29373, 29384, 30060, 30255]
```

2026-11-27 28,984 → 2026-12-26 30,255（+1,271）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `3010ef089884` · [字段定义](../../DATASET.md)*
