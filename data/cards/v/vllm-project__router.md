# vllm-project/router

⭐ 586 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/vllm-project/router) · 组织维护

**vLLM 大规模部署的请求路由器：负载均衡与 P/D 分离**

面向 vLLM 大规模部署的请求转发系统：提供多种负载均衡策略（kv-aware、cache-aware、consistent_hash、power_of_two、round_robin、random），支持 prefill/decode 分离路由、Kubernetes 服务发现、重试与熔断、Prometheus 指标、请求 ID 追踪，以及可选的 WASM 中间件插件。Rust 实现，附 Axum HTTP API，Python 包经 PyPI 分发；gRPC worker 通过 grpc:// URL 路由到 vLLM Rust Inference 后端。为 vLLM 生态的运维与接入层提供组件。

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

- 六种负载均衡策略，含会话亲和与 KV 缓存感知路由
- prefill/decode 分离的专用路由与 Kubernetes 服务发现
- 熔断、重试（408/429/5xx）与 Prometheus 指标端点
- 可选 WASM OnRequest 中间件，默认 fail-closed

## 适用场景

- 在 Kubernetes 中为多副本 vLLM worker 做负载均衡
- prefill 与 decode 阶段分离部署时的请求路由
- 需要熔断、重试与请求追踪的推理网关层

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L5: A high-performance and light-weight request forwarding system for vLLM large scale deployments, providing advanced l
> L10: - **Load Balancing**: Multiple algorithms (kv-aware, cache-aware, power of two, consistent hashing, random, round r
> L13: - **Service Discovery**: Kubernetes-native worker management and health monitoring

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/router 星数(近 19 点)"
    x-axis ["2026-12-01", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 536 --> 590
    line [540, 545, 547, 549, 552, 553, 554, 561, 565, 567, 568, 569, 571, 572, 573, 577, 578, 579, 586]
```

2026-12-01 540 → 2026-12-31 586（+46）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `53afc8f8d1ef` · [字段定义](../../DATASET.md)*
