# ROCm/rocm-aic

⭐ 21 · Shell · MIT · 推送 2026-12-24 · [GitHub](https://github.com/ROCm/rocm-aic) · [官网](https://rocm.github.io/rocm-aic/) · 组织维护

**AMD GPU 上的分布式共享 KV Cache 推理基础设施**

ROCm AMD Infinity Context 是面向大语言模型的分离式 KV-cache 推理栈，将 vLLM 服务框架与 LMCache 块管理器组合，把 KV 张量卸载到 GPU 显存、CPU 内存、本地 NVMe 与 RDMA 文件系统的分层存储中。目标是让长上下文可被约 1000 块 AMD GPU 共享访问，避免重复计算。以 Docker 镜像构建运行（make build/up），提供 nightly wheel、Slurm 多节点文档、Prometheus 指标与基准工具。当前为早期技术预览，不建议用于生产负载。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 将 vLLM 与 LMCache 组合为统一 KV-cache 分层卸载栈
- 支持 GPU VRAM/CPU DRAM/NVMe/RDMA 文件系统四级存储
- 提供 nightly wheel、Slurm 集群与多节点 llm-d router 文档
- 内置 Prometheus 指标、遥测与基准绘图工具链

## 适用场景

- 在 AMD GPU 集群上为长上下文推理共享 KV cache
- 用 NVMe/NFS 分层存储降低长上下文重复计算
- 按 docs/SLURM_SPUR.md 在 Slurm 集群部署服务
- 通过 Prometheus 指标监控推理栈运行状态

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: ROCm(tm) AMD Infinity Context (AIC) is a disaggregated KV-cache inference stack
> L36: (vLLM) with a KV-cache block manager (LMCache) to offload KV tensors across a
> L40: It focuses on enabling a low-latency, shared level of KV cache that can be

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/rocm-aic 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-12-13", "2026-12-24", "2026-12-25"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-26 19 → 2026-12-25 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `fced55dcff32` · [字段定义](../../DATASET.md)*
