# vllm-project/router

⭐ 589 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/vllm-project/router) · 组织维护

**vLLM 大规模部署的请求路由器：负载均衡与 P/D 分离**

面向 vLLM 大规模部署的请求转发系统，用 Rust 实现（Axum HTTP API），提供多种负载均衡算法（kv-aware、cache-aware、一致性哈希、round robin 等）、prefill/decode 分离路由、Kubernetes 服务发现、熔断与重试、Prometheus 指标和请求 ID 追踪，另支持 gRPC worker 后端与可选 WASM 中间件。安装途径为 PyPI 包或从源码构建（需 Rust/Cargo）。目标用户是运行和维护 vLLM 推理集群的工程团队。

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
- Prefill-Decode 分离部署的专用路由与 KV 传输
- Kubernetes 原生服务发现与健康监测
- 熔断器状态机、指数退避重试与 Prometheus 指标

## 适用场景

- 大规模 vLLM 部署中在多 worker 间分发推理请求
- prefill/decode 分离架构下按阶段路由请求
- Kubernetes 环境中自动发现和管理 vLLM worker

## 场景标签

 · 领域:LLM 基础设施/推理部署

## 证据(README 行号)

> L5: A high-performance and light-weight request forwarding system for vLLM large scale deployments, providing advanced l
> L10: - **Load Balancing**: Multiple algorithms (kv-aware, cache-aware, power of two, consistent hashing, random, round r

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/router 星数(近 19 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 543 --> 592
    line [547, 549, 552, 553, 554, 561, 565, 567, 568, 569, 571, 572, 573, 577, 578, 579, 586, 588, 588]
```

2026-12-03 547 → 2027-01-02 588（+41）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `23ab61c70509` · [字段定义](../../DATASET.md)*
