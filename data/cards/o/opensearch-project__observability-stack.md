# opensearch-project/observability-stack

⭐ 46 · JavaScript · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/opensearch-project/observability-stack) · [官网](https://observability.opensearch.org/) · 组织维护

**为微服务与 AI agent 监控提供预配置的可观测性栈**

基于 OpenTelemetry、OpenSearch 与 Prometheus 的完整可观测性栈，通过 OTLP 接收日志、指标与追踪数据，组件包括 OTel Collector、Data Prepper、OpenSearch、Prometheus（Cortex 引擎）、Alertmanager 与 OpenSearch Dashboards，并按 OTel Gen-AI 语义约定为 AI agent 提供追踪标准化。支持 Docker Compose 一键安装、Helm 部署到 Kubernetes，以及 AWS 托管服务部署（CLI 安装器/CDK）；默认附带 multi-agent 示例服务生成样例遥测数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 按 OTel Gen-AI 语义约定标准化 AI agent 追踪数据
- 三种部署路径：一键安装脚本、Docker Compose、Kubernetes Helm
- 可选 eBPF（OBI）无代码侵入追踪 HTTP/gRPC/数据库调用
- 内置 agent 示例服务与可选 LLM judge 评估 canary

## 适用场景

- 监控微服务与 Web 应用的日志、指标与追踪
- 为 AI agent 应用接入标准化的可观测性管道
- 在 Kubernetes 或 AWS 托管服务上部署观测栈
- 无需修改代码即可追踪存量服务（eBPF）

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Observability Stack is an open-source stack designed for modern distributed systems. Built on OpenTelemetry, OpenSea
> L166: Observability Stack accepts telemetry data via the OpenTelemetry Protocol (OTLP) and follows the OpenTelemetry Gen
> L276: The agents send trace-correlated application logs and sessions. An opt-in LLM eval canary (`INCLUDE_COMPOSE_AGENT_

## 星数曲线

```mermaid
xychart-beta
    title "opensearch-project/observability-stack 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-12-04", "2026-12-19"]
    y-axis "stars" 44 --> 47
    line [45, 46, 46]
```

2026-11-20 45 → 2026-12-19 46（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `f0efa92a3c53` · [字段定义](../../DATASET.md)*
