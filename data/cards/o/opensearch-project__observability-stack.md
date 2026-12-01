# opensearch-project/observability-stack

⭐ 45 · JavaScript · Apache-2.0 · 推送 2026-11-26 · [GitHub](https://github.com/opensearch-project/observability-stack) · [官网](https://observability.opensearch.org/) · 组织维护

**为微服务与 AI agents 提供预配置可观测性栈**

基于 OpenTelemetry、OpenSearch 与 Prometheus 组合的开源可观测性栈，组件包括 OTel Collector、Data Prepper、OpenSearch、Prometheus（Cortex 引擎）、Alertmanager 与 OpenSearch Dashboards，接收 OTLP 数据用于存储、索引、检索日志与追踪并支持指标告警。针对 AI agents 遵循 OpenTelemetry Gen-AI 语义约定，提供 OTLP gRPC/HTTP 双端点，附 OpenTelemetry 手动埋点与 Strands SDK 埋点示例、eBPF 无代码改动的追踪方式，以及多 agent 示例服务（含可选 LLM judge 评测）。部署方式覆盖 Docker Compose、交互式安装脚本、Helm 与 AWS 托管服务（CLI 安装器/CDK）。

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

- 组件化架构：OTel Collector、Data Prepper、OpenSearch、Prometheus(Cortex)、Alertmanager、Dashboards
- 遵循 OpenTelemetry Gen-AI 语义约定的 agent 可观测性，OTLP 4317(gRPC)/4318(HTTP) 双端点
- 四种部署路径：一键安装脚本、Docker Compose、Kubernetes Helm、AWS 托管服务(CLI/CDK)
- eBPF（OBI）无代码改动追踪 HTTP/gRPC/数据库调用；内置 agent 示例与评测 canary

## 适用场景

- 集中收集与检索微服务的日志、追踪与指标并配置告警
- 按 Gen-AI 语义约定采集 AI agent 的 traces、sessions 与应用日志
- 无需修改代码，通过 eBPF 追踪多语言服务的跨服务调用
- 在 AWS 托管服务上部署同构的监控栈

## 场景标签

`LLM 可观测性` · 领域:评测与运维

## 证据(README 行号)

> L5: Observability Stack is an open-source stack designed for modern distributed systems. Built on OpenTelemetry, OpenSea
> L166: Observability Stack accepts telemetry data via the OpenTelemetry Protocol (OTLP) and follows the OpenTelemetry Gen

## 星数曲线

```mermaid
xychart-beta
    title "opensearch-project/observability-stack 星数(近 6 点)"
    x-axis ["2026-10-29", "2026-10-30", "2026-11-06", "2026-11-08", "2026-11-19", "2026-12-01"]
    y-axis "stars" 42 --> 46
    line [43, 44, 43, 44, 45, 45]
```

2026-10-29 43 → 2026-12-01 45（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `a8eda16cd962` · [字段定义](../../DATASET.md)*
