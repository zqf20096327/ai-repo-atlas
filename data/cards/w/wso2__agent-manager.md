# wso2/agent-manager

⭐ 122 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/wso2/agent-manager) · [官网](https://wso2.github.io/agent-manager/) · 组织维护

**企业级 AI Agent 部署治理控制平面**

WSO2 Agent Manager 是面向企业的开源控制平面，用于部署、管理与治理 AI Agent：在 Kubernetes 上运行 Agent 并提供版本与配置的生命周期管理，通过基于 OpenTelemetry 的自动插桩采集追踪、指标与日志，并支持策略执行、访问控制与合规治理；内置部署基于 OpenChoreo，同时可纳管外部已部署的 Agent。组件含 Web 管理控制台、后端 API、trace 查询 API 与 Python 插桩包，通过 Helm charts 部署。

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

## 能力要点

- 统一控制平面管理 Agent 版本、配置与部署
- 基于 OpenTelemetry 的零代码改动自动插桩
- 内部与外部部署 Agent 一并监控与治理
- 提供 Helm charts 进行 Kubernetes 部署

## 适用场景

- 企业在 Kubernetes 上大规模部署 AI Agent
- 对多框架 Agent 统一执行治理策略与访问控制
- 集中采集与查询 Agent 的追踪、指标和日志
- 纳管已部署在外部的第三方 Agent

## 场景标签

`LLM 可观测性` `MLOps` · 领域:评测与运维

## 证据(README 行号)

> L7: An open control plane designed for enterprises to deploy, manage, and govern AI agents at scale.
> L11: WSO2 Agent Manager provides a comprehensive platform for enterprise AI agent management. It enables organizations t

## 星数曲线

```mermaid
xychart-beta
    title "wso2/agent-manager 星数(近 8 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-16", "2026-11-22", "2026-11-28", "2026-12-05", "2026-12-07"]
    y-axis "stars" 110 --> 123
    line [111, 116, 117, 119, 120, 121, 122, 122]
```

2026-11-07 111 → 2026-12-07 122（+11）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `04e4f469590b` · [字段定义](../../DATASET.md)*
