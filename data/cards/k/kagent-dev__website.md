# kagent-dev/website

⭐ 23 · TypeScript · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/kagent-dev/website) · [官网](https://kagent.dev) · 组织维护

**给开发者的 Kubernetes 原生 AI agent 框架文档站**

本仓库是 kagent 与 kMCP 的网站与文档。kagent 定位为 Kubernetes 原生的 AI agent 构建框架，供开发者在 Kubernetes 上构建、部署和管理 AI agent；其 agent 运行于 Agent Substrate（Kubernetes 原生 agent 运行时），每个 agent 有独立沙箱，空闲时挂起，可在最短约 150ms 内恢复。kagent 与 Agent Substrate 均为 CNCF Sandbox 项目，并提供 Agent Substrate 计算器用于估算唤醒时间与资源需求。本地开发指引见 DEVELOPMENT.md。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Kubernetes 原生框架，支持构建、部署和管理 AI agent
- Agent Substrate 运行时：每 agent 独立沙箱，空闲挂起，恢复时间最短约 150ms
- kagent 与 Agent Substrate 均为 CNCF Sandbox 项目
- 提供 Agent Substrate 计算器估算唤醒时间与资源需求

## 适用场景

- 在 Kubernetes 集群中部署和管理 AI agent
- 为 agent 运行时做唤醒时间与资源配置估算
- 查阅 kagent 与 kMCP 的使用文档并参与社区（Discord）

## 场景标签

 · 领域:云原生/AI Agent 基础设施

## 证据(README 行号)

> L7: **kagent** is a Kubernetes native framework for building AI agents. Kubernetes is the most popular orchestration pla
> L9: kagent runs agents on Agent Substrate, a Kubernetes-native agent runtime: each agent gets its own sandbox, is suspen

## 星数曲线

```mermaid
xychart-beta
    title "kagent-dev/website 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 22 --> 24
    line [23, 23]
```

2026-11-25 23 → 2026-12-24 23（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `c0e78511decf` · [字段定义](../../DATASET.md)*
