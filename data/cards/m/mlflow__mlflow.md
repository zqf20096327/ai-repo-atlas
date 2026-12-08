# mlflow/mlflow

⭐ 29,108 · Python · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/mlflow/mlflow) · [官网](https://mlflow.org) · 组织维护

**面向 AI 工程团队的开源平台：追踪、评测、监控 Agent 与 LLM 应用**

MLflow 定位为面向 agents、LLMs 与 ML 模型的开源 AI 工程平台，提供四大核心模块：基于 OpenTelemetry 的可观测性追踪、含 50+ 内置指标与 LLM judge 的系统评测、带版本与血缘追踪的 Prompt 管理与自动优化、以及 OpenAI 兼容接口的 AI Gateway（路由、限流、降级、成本控制）。同时覆盖传统 ML 生命周期的实验追踪、模型注册与部署。支持自托管，可运行于 Docker/Kubernetes/云平台，支持 Python、TypeScript、Java 等语言。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.0 天,年发版 33,447 位贡献者
- 涨星:近 1 天 **+17**(自 20261016 起算)
- 平台:— · 协议:OPENAI-API / MCP / OLLAMA

## 能力要点

- 基于 OpenTelemetry 的 LLM/Agent 全链路追踪，原生集成 MCP
- 50+ 内置评测指标与 LLM judge，支持自定义
- Prompt 版本管理与自动优化
- OpenAI 兼容的 AI Gateway：路由、限流、fallback、A/B 流量切分

## 适用场景

- 为生产环境的 LLM 应用接入追踪与质量监控
- 对 Agent 应用做系统化评测并追踪指标回归
- 统一 API 网关管理多家模型提供商的调用与成本
- 管理机器学习实验与模型注册发布流程

## 场景标签

`提示工程` `LLM 可观测性` `模型评测` `MLOps` · 领域:Agent 开发

## 证据(README 行号)

> L7: MLflow is the largest open source **AI engineering platform for agents, LLMs, and ML models**. MLflow enables teams 
> L14: MLflow's comprehensive feature set for agents and LLM applications includes production-grade observability, evaluat
> L104:  AI Gateway

## 星数曲线

```mermaid
xychart-beta
    title "mlflow/mlflow 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 28687 --> 29146
    line [28725, 28750, 28767, 28786, 28792, 28812, 28820, 28839, 28861, 28873, 28901, 28914, 28925, 28931, 28946, 28968, 28984, 28999, 29006, 29020, 29039, 29054, 29067, 29091, 29097, 29108, 29108]
```

2026-11-08 28,725 → 2026-12-08 29,108（+383）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `173bcf792b25` · [字段定义](../../DATASET.md)*
