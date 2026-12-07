# smg-project/smg

⭐ 767 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/smg-project/smg) · [官网](https://lightseek.org/smg) · 组织维护

**面向大规模 LLM 部署的引擎无关模型路由网关**

用 Rust 编写的 LLM 网关，集中管理推理 worker 生命周期，在自托管引擎与云服务商之间做流量负载均衡，统一暴露单一端点。核心机制包括基于 KV-cache 状态的 radix tree 缓存感知路由、原生 gRPC 流水线、prefill/decode 分离、10 种路由策略、Kubernetes pod 发现、多租户控制、OIDC/API-key 认证、WASM 中间件插件、MCP 工具执行，以及 90+ Prometheus 指标与 OpenTelemetry 追踪。聊天历史存储支持 PostgreSQL、Oracle、Redis 或内存，数据留在用户自有基础设施内。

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

- 缓存感知路由：以 radix tree 跟踪各 worker 的 KV-cache 状态复用前缀
- OpenAI Chat Completions/Responses/Embeddings 与 Anthropic Messages、Gemini Interactions 等多套 API 覆盖
- 10 种路由策略与 21 个 tool-call 解析器、16 个 reasoning 解析器
- SWIM gossip 与 CRDT 复制状态的多节点高可用部署

## 适用场景

- 统一接入 vLLM/SGLang 等自托管引擎与 OpenAI/Anthropic 等云服务商
- 大规模部署中最大化 GPU 利用率并均衡多个推理 worker 的负载
- 多租户场景下按租户做优先级调度、限流与可观测性监控

## 场景标签

`模型网关` · 领域:Agent 开发

## 证据(README 行号)

> L15: Engine-agnostic, high-performance model-routing gateway for large-scale LLM deployments. SMG centralizes worker lif
> L24: |**🔌 One API, Any Backend**|Route to self-hosted engines over HTTP or gRPC, or to OpenAI, Anthropic, Gemini, and xA
> L65: |**Self-Hosted Engines**|vLLM · SGLang · TokenSpeed · TensorRT-LLM · MLX (Apple Silicon) · any OpenAI-compatible se

## 星数曲线

```mermaid
xychart-beta
    title "smg-project/smg 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 660 --> 776
    line [669, 703, 709, 712, 717, 721, 722, 723, 726, 730, 731, 732, 735, 736, 737, 739, 745, 746, 750, 752, 754, 757, 762, 764, 767, 767]
```

2026-11-07 669 → 2026-12-07 767（+98）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `571ff2ee8105` · [字段定义](../../DATASET.md)*
