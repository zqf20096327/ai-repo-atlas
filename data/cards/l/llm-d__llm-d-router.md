# llm-d/llm-d-router

⭐ 526 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/llm-d/llm-d-router) · [官网](https://llm-d.ai/docs/architecture/core/router) · 组织维护

**面向 Kubernetes 的 LLM 推理流量智能路由器**

llm-d Router 是推理请求的流量入口，提供基于负载与前缀缓存感知的路由、请求优先级与流控。核心为 Endpoint Picker（EPP），通过 ext-proc 协议与 Envoy 等 L7 代理集成，向数据面注入实时信号以决定请求放置。支持 Standalone（自带 Envoy，sidecar 或独立 service 拓扑）与 Gateway（基于 Kubernetes Gateway API 的 InferencePool）两种部署模式，并提供 P/D、E/P/D 分离推理的协调 sidecar。以 Helm chart 方式部署。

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

- EPP 基于 KV-cache 局部性、当前负载与优先级做请求放置决策
- 支持 Standalone 与 Gateway 两种部署模式及两种 Envoy 拓扑
- InferenceModelRewrite 支持模型名重写，用于 A/B 测试与金丝雀发布
- Disaggregation Sidecar 编排 P/D、E/P/D 多阶段推理生命周期

## 适用场景

- 在 Kubernetes 集群中为 LLM 推理服务做负载与缓存感知路由
- 按优先级与性能目标管理不同推理请求
- 部署 Prefill/Decode 分离的推理流水线
- 通过模型名重写做 A/B 测试与灰度发布

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: The **llm-d Router** is the intelligent entry point for inference traffic, delivering LLM load and prefix-cache awa
> L25: - **Endpoint Picker (EPP)**: The intelligent routing engine that serves as the "brain" of the router. It evaluates 

## 星数曲线

```mermaid
xychart-beta
    title "llm-d/llm-d-router 星数(近 21 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 484 --> 529
    line [487, 490, 493, 495, 497, 498, 500, 502, 503, 504, 506, 507, 509, 511, 512, 513, 516, 518, 522, 525, 526]
```

2026-11-27 487 → 2026-12-26 526（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `a419b8c027ac` · [字段定义](../../DATASET.md)*
