# vllm-project/router

⭐ 573 · Rust · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/vllm-project/router) · 组织维护 · 中文 README

**为 vLLM 大规模部署提供请求路由与负载均衡的路由器**

vLLM Router 是面向 vLLM 大规模部署的请求转发系统，以 Rust 实现并提供 Python 包（vllm-router）。核心机制包括六种负载均衡策略（round_robin、kv_aware、cache_aware、consistent_hash 等）、prefill/decode 分离路由、Kubernetes 服务发现与健康监测、熔断器与指数退避重试、Prometheus 指标端点及可鉴权的 Bearer token 校验；另支持 WASM 中间件插件与 gRPC worker 后端，面向 agent 工作负载提供 Program 调度选项。使用需 Rust/Cargo 工具链或直接从 PyPI 安装。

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

- 六种负载均衡策略，含 KV 感知与前缀缓存感知路由
- prefill/decode 分离部署的专用路由
- Kubernetes 原生服务发现、熔断器、重试与 Prometheus 指标
- 可选 WASM OnRequest 中间件插件与 gRPC worker 后端

## 适用场景

- 为大规模 vLLM 推理集群做请求分发与负载均衡
- 部署 prefill/decode 分离的推理架构
- 在 Kubernetes 中自动发现并管理推理 worker
- 为多轮对话或 agent 工作负载做会话亲和路由

## 场景标签

 · 领域:LLM 基础设施/推理部署

## 证据(README 行号)

> L5: A high-performance and light-weight request forwarding system for vLLM large scale deployments, providing advanced l
> L13: - **Service Discovery**: Kubernetes-native worker management and health monitoring
> L15: - **gRPC workers**: Route to vLLM Rust Inference workers via `grpc://` URLs

## 星数曲线

```mermaid
xychart-beta
    title "vllm-project/router 星数(近 18 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-17", "2026-12-18", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 524 --> 577
    line [528, 530, 539, 540, 545, 547, 549, 552, 553, 554, 561, 565, 567, 568, 569, 571, 572, 573]
```

2026-11-24 528 → 2026-12-23 573（+45）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `c89067fc810e` · [字段定义](../../DATASET.md)*
