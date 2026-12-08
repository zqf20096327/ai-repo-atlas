# vllm-project/router

⭐ 554 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/vllm-project/router) · 组织维护

**为 vLLM 大规模部署提供请求路由与负载均衡的组件**

vLLM 官方生态中的请求转发系统，面向 vLLM 大规模部署场景，提供多种负载均衡算法（kv-aware、cache-aware、一致性哈希、round robin 等）、prefill/decode 分离路由、Kubernetes 原生服务发现与健康监控，并内置熔断器、指数退避重试、Prometheus 指标端点。以 Rust 实现，提供 PyPI 包与 cargo 源码构建两种获取方式，支持 WASM 中间件插件与 gRPC worker 路由。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- kv-aware/cache-aware/一致性哈希等 6 种负载均衡算法
- prefill/decode 分离架构的专门路由，支持 NIXL/NCCL/Mooncake 连接器
- Kubernetes 原生服务发现与 worker 健康监控
- 熔断器、重试与 Prometheus 指标等运维能力

## 适用场景

- 为多副本 vLLM 推理集群做统一入口与请求分发
- 部署 prefill/decode 分离的推理架构
- 在 Kubernetes 中自动发现并管理 vLLM worker 节点

## 场景标签

 · 领域:LLM 基础设施/推理部署

## 证据(README 行号)

> L5: A high-performance and light-weight request forwarding system for vLLM large scale deployments, providing advanced l
> L10: - **Load Balancing**: Multiple algorithms (kv-aware, cache-aware, power of two, consistent hashing, random, round r
> L13: - **Service Discovery**: Kubernetes-native worker management and health monitoring

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/router 星数(近 21 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-08"]
    y-axis "stars" 500 --> 557
    line [504, 509, 511, 512, 517, 518, 519, 520, 521, 523, 527, 528, 530, 539, 540, 545, 547, 549, 552, 553, 553]
```

2026-11-08 504 → 2026-12-08 553（+49）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `654f2a0575e6` · [字段定义](../../DATASET.md)*
