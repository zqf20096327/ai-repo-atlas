# llm-d/llm-d-router

⭐ 518 · Go · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/llm-d/llm-d-router) · [官网](https://llm-d.ai/docs/architecture/core/router) · 组织维护

**Kubernetes 上 LLM 推理流量的感知路由网关**

llm-d Router 是推理请求的入口组件，提供负载与前缀缓存感知路由、请求优先级与流控。核心是 Endpoint Picker（EPP），通过 ext-proc 协议与 Envoy 等代理集成，依据 KV-cache 局部性、负载与优先级做放置决策。支持两种部署模式：自管 Envoy 的 Standalone 模式（sidecar 或独立 service 拓扑），以及经由 Kubernetes Gateway API 的 Gateway 模式。另含 P/D、E/P/D 分解推理的协调 sidecar。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Endpoint Picker 依据 KV-cache 局部性、负载与优先级做路由决策
- Standalone 模式与 Gateway API Gateway 模式两种部署方式
- Disaggregation Sidecar 编排 P/D 与 E/P/D 多阶段推理
- InferenceModelRewrite 支持模型名重写以实现 A/B 测试与金丝雀发布

## 适用场景

- 在 Kubernetes 上为多副本 LLM 推理服务做负载分流
- 按前缀缓存亲和性优化请求放置
- 对模型流量做 A/B 测试和金丝雀发布
- 编排 prefill/decode 分离的推理流水线

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L15: The **llm-d Router** is the intelligent entry point for inference traffic, delivering LLM load and prefix-cache awa
> L17: The router achieves its intelligence through an **Endpoint Picker (EPP)** that integrates with production-grade pro
> L25: - **Endpoint Picker (EPP)**: The intelligent routing engine that serves as the "brain" of the router. It evaluates 

## 星数曲线

```mermaid
xychart-beta
    title "llm-d/llm-d-router 星数(近 21 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 473 --> 522
    line [477, 478, 482, 487, 490, 493, 495, 497, 498, 500, 502, 503, 504, 506, 507, 509, 511, 512, 513, 516, 518]
```

2026-11-24 477 → 2026-12-23 518（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `337e27f470b7` · [字段定义](../../DATASET.md)*
