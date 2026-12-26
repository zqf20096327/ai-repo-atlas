# NikitakWork/orchestra-llm-router

⭐ 3 · Python · MIT · 推送 2026-12-20 · [GitHub](https://github.com/NikitakWork/orchestra-llm-router) · 个人维护

**为开发者提供本地/集群 LLM 后端的确定性路由与故障转移网关**

ORCHESTRA 是一个 LLM 推理路由器与控制平面：将 OpenAI 兼容的推理请求按策略路由到本地或集群后端，支持 latency/cost/fairness/health_load 四种确定性路由策略，按后端提供熔断器（closed/open/half_open）与自动故障转移，并带 React+Tauri 监控控制台查看节点延迟、吞吐与故障转移事件。零依赖模式下配合本地 Ollama 运行，内存存储，暴露 Prometheus 兼容 /metrics；路由路径不使用 LLM 分类器。vLLM/SGLang 适配器与 PostgreSQL 存储、docker-compose 已实现但未做集群实测。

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

- 四种确定性路由策略：latency（EMA）、cost、fairness、health_load
- 按后端熔断器与自动故障转移，透明重定向请求
- OpenAI 兼容网关：/v1/chat/completions，支持 SSE 流式与非流式
- 内置节点故障模拟接口与实时监控控制台

## 适用场景

- 在多个本地 LLM 后端间按延迟或成本策略分配请求
- 验证后端宕机时的故障转移行为（故障模拟接口）
- 通过控制台观测各节点延迟、吞吐与请求分布

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L1: # ORCHESTRA — Deterministic LLM Inference Router & Control Plane
> L3: ORCHESTRA routes OpenAI-compatible inference requests across heterogeneous local and cluster LLM backends with real-
> L16: - **OpenAI-Compatible Gateway:** Exposes `POST /v1/chat/completions` (streaming SSE and non-streaming JSON) with re

## 星数曲线

```mermaid
xychart-beta
    title "NikitakWork/orchestra-llm-router 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-16 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `4d35ead04750` · [字段定义](../../DATASET.md)*
