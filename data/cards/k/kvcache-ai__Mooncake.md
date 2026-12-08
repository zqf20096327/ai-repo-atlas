# kvcache-ai/Mooncake

⭐ 7,200 · C++ · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/kvcache-ai/Mooncake) · [官网](https://kvcache-ai.github.io/Mooncake/) · 组织维护 · 中文 README

**为 LLM 推理/训练提供 KVCache 分布式缓存池与传输引擎的平台**

Mooncake 是面向大规模 LLM 推理与训练的基础设施项目，采用以 KVCache 为中心的 PD 分离架构，利用 GPU 集群中的 CPU、DRAM、SSD 资源构建分布式 KV cache 池。包含三个组件：跨异构网络与加速器的低延迟数据传输框架 Transfer Engine（支持 RDMA/TCP 等多协议、拓扑感知路由、多 NIC 带宽聚合、自动故障切换）、分布式 KV cache 与模型权重管理层 Mooncake Store，以及弹性 MoE 服务的 Mooncake EP & PG。以 PyPI 包分发，含 CUDA/NPU/ROCm 等多种构建变体，并提供 Docker 镜像。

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

- Transfer Engine 统一接口支持 TCP/RDMA/NVLink 等多种传输协议与自动故障切换
- 多 RDMA NIC 带宽聚合与基于 NUMA 拓扑的路径选择
- 与 SGLang、vLLM 等推理引擎深度集成，支持跨实例 KV cache 共享
- 提供 PyPI 的 CUDA/NPU/MUSA/ROCm 等多硬件构建版本及 Docker 镜像

## 适用场景

- 为大规模 LLM 推理部署搭建 PD 分离与分布式 KV cache 池
- 在多节点集群间高速传输 KV cache、权重与嵌入数据
- 分布式 RL 训练中 rollout 与训练端之间的数据/权重同步
- 弹性 MoE 推理的专家并行部署

## 场景标签

`推理引擎` `强化学习` · 领域:训练与推理

## 证据(README 行号)

> L83: Mooncake is an infrastructure project for large-scale LLM inference and training. It features a KV cache-centric di
> L85: Mooncake includes a high-performance Transfer Engine for low-latency data movement across heterogeneous networks an

## 星数曲线

```mermaid
xychart-beta
    title "kvcache-ai/Mooncake 星数(近 27 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 6984 --> 7219
    line [7003, 7017, 7025, 7028, 7033, 7040, 7045, 7055, 7061, 7071, 7084, 7092, 7101, 7107, 7119, 7131, 7142, 7151, 7155, 7161, 7166, 7182, 7190, 7196, 7198, 7200, 7200]
```

2026-11-08 7,003 → 2026-12-08 7,200（+197）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `407d3f0eff7e` · [字段定义](../../DATASET.md)*
