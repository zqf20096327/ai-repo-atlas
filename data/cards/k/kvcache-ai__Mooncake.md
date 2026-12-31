# kvcache-ai/Mooncake

⭐ 7,398 · C++ · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/kvcache-ai/Mooncake) · [官网](https://kvcache-ai.github.io/Mooncake/) · 组织维护 · 中文 README

**面向大规模 LLM 推理与训练的 KVCache 分离式服务平台**

Mooncake 是 Moonshot AI 为 Kimi 服务构建的 LLM 服务基础设施，采用以 KVCache 为中心的分离式架构，将 prefill 与 decode 集群解耦，并利用 GPU 集群中闲置的 CPU、DRAM 与 SSD 资源构建分布式 KVCache 池。包含三大组件：跨异构网络与加速器低延迟搬运数据的 Transfer Engine、分布式 KV 缓存与模型权重管理的 Mooncake Store、面向弹性 MoE 服务的 Mooncake EP & PG。与 SGLang、vLLM 等推理框架深度集成，以 PyPI 多种硬件变体 wheel 形式发布。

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

- Transfer Engine 支持多 RDMA NIC 带宽聚合与拓扑感知路径选择
- Mooncake Store 提供分布式 KV 缓存与模型权重管理
- 被 vLLM、SGLang、TensorRT-LLM、LMDeploy 等多个推理框架集成
- 提供 CUDA/NPU/MUSA/ROCm 等多种硬件变体的 PyPI 安装包

## 适用场景

- 为 vLLM/SGLang 部署配置 PD 分离式推理
- 在多节点集群中共享与复用 KV 缓存
- 在分离式 RL 训练中进行 rollout 与训练间的权重/数据同步

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L88: Mooncake is an infrastructure project for large-scale LLM inference and training. It features a KV cache-centric di
> L90: Mooncake includes a high-performance Transfer Engine for low-latency data movement across heterogeneous networks an
> L1: A KVCache-centric Disaggregated Architecture for LLM Serving

## 星数曲线

```mermaid
xychart-beta
    title "kvcache-ai/Mooncake 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-30", "2026-12-31"]
    y-axis "stars" 7143 --> 7421
    line [7166, 7182, 7190, 7196, 7198, 7200, 7213, 7237, 7253, 7260, 7265, 7275, 7281, 7290, 7301, 7315, 7326, 7329, 7335, 7348, 7353, 7360, 7364, 7370, 7375, 7390, 7398]
```

2026-12-02 7,166 → 2026-12-31 7,398（+232）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `60771facd25f` · [字段定义](../../DATASET.md)*
