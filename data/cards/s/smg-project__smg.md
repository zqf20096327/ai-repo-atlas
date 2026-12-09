# smg-project/smg

⭐ 768 · Rust · Apache-2.0 · 推送 2026-12-08 · [GitHub](https://github.com/smg-project/smg) · [官网](https://lightseek.org/smg) · 组织维护

**面向大规模 LLM 部署的 Rust 模型路由网关**

SMG（Shepherd Model Gateway）是一个引擎无关的 LLM 网关，集中管理推理 worker 生命周期，在自托管引擎与云厂商之间做流量均衡与负载分配，提供统一 API 端点。关键机制包括基于 KV-cache 状态的 radix tree 前缀感知路由、原生流式 gRPC 管线、tokenization 缓存、prefill/decode 分离、10 种路由策略、WASM 中间件插件与 MCP 工具执行。企业侧特性涵盖多租户控制、API-key 认证与 OIDC、90+ Prometheus 指标与 OpenTelemetry 追踪，聊天历史存储可在自有基础设施内。提供 Docker 镜像与 Python 启动器。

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

- Cache-aware routing 用 radix tree 追踪各 worker KV-cache 以复用前缀
- 统一 OpenAI/Anthropic/Gemini API 兼容，覆盖 HTTP 与 gRPC 后端
- 10 种路由策略与 Kubernetes 原生 pod 发现
- WASM 插件扩展与 MCP 工具执行（含审批策略与审计日志）

## 适用场景

- 把多个 vLLM/SGLang/TensorRT-LLM worker 收敛到一个统一端点做负载均衡
- 同时接入自托管引擎与 OpenAI/Anthropic/Gemini 等云厂商 API
- 多租户场景下需要按租户做优先级调度、认证与可观测性
- 生产部署中需要聊天历史与数据不出自有基础设施

## 场景标签

`模型网关` `推理引擎` · 领域:Agent 开发

## 证据(README 行号)

> L15: Engine-agnostic, high-performance model-routing gateway for large-scale LLM deployments. SMG centralizes worker lif
> L29: **API Coverage:** OpenAI Chat Completions, Completions, Embeddings, Rerank, and Classify; Responses and Conversatio

## 星数曲线

```mermaid
xychart-beta
    title "smg-project/smg 星数(近 24 点)"
    x-axis ["2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09"]
    y-axis "stars" 704 --> 773
    line [709, 712, 717, 721, 722, 723, 726, 730, 731, 732, 735, 736, 737, 739, 745, 746, 750, 752, 754, 757, 762, 764, 767, 768]
```

2026-11-10 709 → 2026-12-09 768（+59）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `1b3d266f6cd2` · [字段定义](../../DATASET.md)*
