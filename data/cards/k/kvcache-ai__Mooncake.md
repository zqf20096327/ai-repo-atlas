# kvcache-ai/Mooncake

⭐ 7,348 · C++ · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/kvcache-ai/Mooncake) · [官网](https://kvcache-ai.github.io/Mooncake/) · 组织维护 · 中文 README

**为 Kimi 等大规模 LLM 推理与训练提供 KVCache 为中心的分离式服务平台**

Mooncake 是面向大规模 LLM 推理与训练的基础设施项目，采用以 KVCache 为中心的分离式架构，将 prefill 与 decode 集群分离，并利用 GPU 集群中闲置的 CPU、DRAM 与 SSD 资源构建分离式 KVCache 池。包含三个组件：Transfer Engine 提供跨异构网络与加速器的低延迟数据传输，支持多 RDMA NIC、拓扑感知路由与自动故障切换；Mooncake Store 提供分布式 KV cache 与模型权重管理；Mooncake EP & PG 支持弹性 MoE serving。以 PyPI 包形式分发，提供 CUDA、NPU、MUSA、ROCm 等多种构建变体。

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
- 分离式架构将 prefill 与 decode 集群解耦并构建分布式 KVCache 池
- 与 SGLang、vLLM、TensorRT-LLM、LMDeploy 等推理引擎集成
- 提供 CUDA/NPU/MUSA/ROCm 多硬件平台的 PyPI 分发

## 适用场景

- 为多节点 LLM 推理集群搭建分布式 KVCache 池
- 在 vLLM/SGLang 中启用 PD 分离式部署
- 大规模 RL 训练中在 rollout 与 trainer 之间同步权重
- 跨推理实例复用 prefix cache 以降低重复计算

## 场景标签

`推理引擎` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L87: Mooncake is an infrastructure project for large-scale LLM inference and training. It features a KV cache-centric di
> L89: Mooncake includes a high-performance Transfer Engine for low-latency data movement across heterogeneous networks an
> L61: - **Dec 19, 2025**: Mooncake Transfer Engine has been directly integrated into vLLM v1 as a KV Connector in PD-disa

## 星数曲线

```mermaid
xychart-beta
    title "kvcache-ai/Mooncake 星数(近 27 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23"]
    y-axis "stars" 7083 --> 7372
    line [7107, 7119, 7131, 7142, 7151, 7155, 7161, 7166, 7182, 7190, 7196, 7198, 7200, 7213, 7237, 7253, 7260, 7265, 7275, 7281, 7290, 7301, 7315, 7326, 7329, 7335, 7348]
```

2026-11-24 7,107 → 2026-12-23 7,348（+241）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `0eb478361e87` · [字段定义](../../DATASET.md)*
