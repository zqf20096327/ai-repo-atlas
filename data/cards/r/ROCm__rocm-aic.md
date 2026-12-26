# ROCm/rocm-aic

⭐ 21 · Shell · MIT · 推送 2026-12-25 · [GitHub](https://github.com/ROCm/rocm-aic) · [官网](https://rocm.github.io/rocm-aic/) · 组织维护

**AMD GPU 上的分布式共享低延迟 KV Cache 推理栈**

ROCm AMD Infinity Context（AIC）是面向大语言模型的 KV-cache 分离式推理栈，运行在 AMD GPU 上：将 vLLM 服务框架与 LMCache 块管理器组合，把 KV 张量卸载到 GPU VRAM、CPU DRAM、本地 NVMe 与 RDMA 文件系统的分层存储，使长上下文可被约千卡规模的 GPU 共享访问而无需重算。通过 Docker/BuildKit 构建统一镜像，提供 nightly wheel、指标遥测（Prometheus/NIXL）、Slurm 与多节点部署文档。当前为早期预览版，不建议生产负载。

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

- vLLM + LMCache 组合的分层 KV cache 卸载（VRAM/DRAM/NVMe/RDMA）
- 面向 O(1000) GPU 的共享低延迟 KV cache 访问
- 提供 nightly wheel、Prometheus 遥测与 Slurm/多节点部署文档

## 适用场景

- 在 AMD MI350 系列 GPU 集群上服务长上下文大模型
- 多节点部署时共享 KV cache 避免重算
- 构建带指标遥测的推理基准与性能分析环境

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L34: ROCm(tm) AMD Infinity Context (AIC) is a disaggregated KV-cache inference stack
> L35: for large language models on AMD GPUs. It combines an LLM serving framework
> L36: (vLLM) with a KV-cache block manager (LMCache) to offload KV tensors across a

## 星数曲线

```mermaid
xychart-beta
    title "ROCm/rocm-aic 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-13", "2026-12-24", "2026-12-26"]
    y-axis "stars" 18 --> 22
    line [19, 20, 21, 21]
```

2026-11-27 19 → 2026-12-26 21（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `681489c07af5` · [字段定义](../../DATASET.md)*
