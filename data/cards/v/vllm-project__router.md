# vllm-project/router

⭐ 540 · Rust · Apache-2.0 · 推送 2026-11-29 · [GitHub](https://github.com/vllm-project/router) · 组织维护

**vLLM 大规模部署的请求路由与负载均衡器**

面向 vLLM 大规模部署的轻量请求转发系统，以 Rust 实现并提供 Python 包。核心机制包括多种负载均衡算法（kv_aware、cache-aware、consistent_hash、round robin 等）、prefill/decode 分离路由（支持 NIXL、NCCL、Mooncake 连接器）、Kubernetes 服务发现、熔断器、指数退避重试、Prometheus 指标，以及可加载 WASM 中间件插件的 OnRequest 钩子。面向运维 vLLM 集群的工程师使用。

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

- 多种负载均衡算法：kv_aware、cache-aware、consistent_hash 等
- prefill/decode 分离路由，支持 NIXL/NCCL/Mooncake 连接器
- Kubernetes 原生服务发现与健康监控
- 熔断器、重试逻辑与 Prometheus 指标端点

## 适用场景

- 为多副本 vLLM 集群做请求分发与会话亲和
- 部署 prefill/decode 分离的推理架构
- 在 Kubernetes 中自动发现并管理 vLLM worker
- 为推理服务增加熔断、重试与指标采集

## 场景标签

 · 领域:LLM 基础设施/推理部署

## 证据(README 行号)

> L5: A high-performance and light-weight request forwarding system for vLLM large scale deployments, providing advanced l
> L10: - **Load Balancing**: Multiple algorithms (`kv_aware`, cache-aware, power of two, consistent hashing, random, round
> L13: - **Service Discovery**: Kubernetes-native worker management and health monitoring

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/router 星数(近 21 点)"
    x-axis ["2026-10-28", "2026-10-29", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-30"]
    y-axis "stars" 478 --> 545
    line [483, 487, 490, 491, 483, 504, 509, 511, 512, 517, 518, 519, 520, 521, 523, 527, 528, 530, 539, 540, 540]
```

2026-10-28 483 → 2026-11-30 540（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `2ca632e25006` · [字段定义](../../DATASET.md)*
