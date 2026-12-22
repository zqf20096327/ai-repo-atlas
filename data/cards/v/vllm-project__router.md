# vllm-project/router

⭐ 572 · Rust · Apache-2.0 · 推送 2026-12-21 · [GitHub](https://github.com/vllm-project/router) · 组织维护

**为 vLLM 大规模部署提供请求路由与负载均衡的组件**

面向 vLLM 大规模部署的请求转发系统，基于 Rust（Axum HTTP API）实现，提供多种负载均衡算法（round_robin、consistent_hash、cache_aware、kv_aware 等）、prefill/decode 分离路由、Kubernetes 服务发现、熔断器、重试、Prometheus 指标与请求 ID 追踪。支持 gRPC worker 后端与可选 WASM 中间件，面向 agent 工作负载提供调度选项。以 PyPI 包发布，也可从源码构建；本项目是 SGLang Model Gateway 的 fork。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 6 种负载均衡策略，含会话亲和与 KV 缓存感知路由
- prefill/decode 分离（P/D disaggregation）专用路由
- Kubernetes 原生服务发现与健康监控，熔断器/重试/Prometheus 指标
- gRPC worker 后端与可选 WASM OnRequest 中间件

## 适用场景

- 为多副本 vLLM 部署做请求分发与负载均衡
- 在 K8s 集群中自动发现并管理推理 worker
- 多轮对话场景按会话亲和复用 KV 缓存
- prefill 与 decode 分离部署的流量编排

## 场景标签

 · 领域:LLM 基础设施/推理服务路由

## 证据(README 行号)

> L5: A high-performance and light-weight request forwarding system for vLLM large scale deployments, providing advanced l
> L9: - **Core Architecture**: Request routing framework and async processing patterns
> L13: - **Service Discovery**: Kubernetes-native worker management and health monitoring

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/router 星数(近 17 点)"
    x-axis ["2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22"]
    y-axis "stars" 524 --> 576
    line [528, 530, 539, 540, 545, 547, 549, 552, 553, 554, 561, 565, 567, 568, 569, 571, 572]
```

2026-11-23 528 → 2026-12-22 572（+44）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `92423431fbe8` · [字段定义](../../DATASET.md)*
