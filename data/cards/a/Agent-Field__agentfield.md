# Agent-Field/agentfield

⭐ 2,726 · Go · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/Agent-Field/agentfield) · [官网](http://www.agentfield.ai) · 组织维护

**把 AI agent 作为 API 服务运行、治理与观测的控制平面框架**

开源（Apache 2.0）框架加控制平面：用 Python/Go/TypeScript 编写 worker 函数，框架将其暴露为 REST 端点，任何服务可调用；控制平面负责路由、队列、重试、内存、DAG 追踪与签名审计。每个 agent 拥有 W3C DID 身份与访问策略，支持人工审批暂停、金丝雀发布与 Prometheus 指标。面向需要在生产中让其他软件调用 agent 的开发团队；无状态 Go 控制平面可水平扩展，含 Docker Compose 与 Kubernetes 部署路径。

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

- Python/Go/TS 函数自动暴露为 REST 端点，无需 DSL 或 YAML
- 每个 agent 具备 W3C DID 加密身份、策略门控与签名审计
- 编排 CodeAF 及 Claude Code/Codex 等 coding harness 作为多轮任务执行器
- 支持人工审批暂停、金丝雀发布、DAG 可观测性与 Prometheus /metrics

## 适用场景

- 让公司内部多个服务通过 API 调用 AI agent
- 为需要人工审批的低置信度决策构建带审计的工作流
- 在 Kubernetes 上横向扩展上千个 agent 调用分支

## 场景标签

`Agent 框架` · 领域:Agent 开发

## 证据(README 行号)

> L13: AgentField is an open-source framework and control plane for digital AI workers. You write a worker as plain Python
> L117: Most agent tools help you **write** agent logic. AgentField is what **runs** it in production: the layer that make

## 星数曲线

```mermaid
xychart-beta
    title "Agent-Field/agentfield 星数(近 25 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 2662 --> 2731
    line [2667, 2668, 2669, 2671, 2674, 2675, 2680, 2686, 2687, 2689, 2691, 2694, 2702, 2703, 2705, 2708, 2709, 2713, 2716, 2718, 2720, 2721, 2722, 2725, 2726]
```

2026-11-25 2,667 → 2026-12-24 2,726（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 mid · 依据 README sha `4b14e95b12af` · [字段定义](../../DATASET.md)*
