# kindlingai/gr8

⭐ 91 · Cuda · MIT · 推送 2026-11-29 · [GitHub](https://github.com/kindlingai/gr8) · 组织维护

**在消费级硬件上从零实现的 CUDA 本地推理引擎**

gr8 是一个从零用 CUDA 编写的推理引擎，面向 DGX Spark（GB10）设备，在 1–6 台机器上以张量并行/RDMA 方式服务 GLM、DeepSeek、Qwen 等多个模型，对首个节点暴露 OpenAI 兼容 API。服务运行时不依赖 vLLM、PyTorch 或 NCCL。按模型提供 Docker recipe（kindlingai/recipes 仓库中的 Compose 配置），附带 Kindling dash 网页监控解码/预填充速度、KV 缓存与节点状态，支持模型间秒级切换。当前为 beta 版本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从零实现的 CUDA 推理引擎，serve 时不使用 vLLM/PyTorch/NCCL
- 支持 1–6 台 DGX Spark（GB10）间的张量并行，含 RDMA
- 提供 OpenAI 兼容 API 与 Kindling dash 监控/控制页面
- int4 KV 缓存采用 Hadamard 旋转的混合精度压缩方案

## 适用场景

- 在没有大型集群的本地 DGX Spark 设备上服务大模型
- 多台 GB10 机器组成小集群跑长上下文推理
- 通过 OpenAI 兼容 API 接入本地部署的模型

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L10: the model, see below), with an OpenAI-compatible API on the first box. gr8 is written from scratch in CUDA and uses
> L9: gr8 serves GLM-5.3, GLM-5.3-Flash, DeepSeek-V4.1-Flash, Qwen3.8-Flash-Next, Inkling-2-Mini, Qwen3-VL-Embedding and D

## 星数曲线

```mermaid
xychart-beta
    title "kindlingai/gr8 星数(近 12 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30"]
    y-axis "stars" 61 --> 93
    line [63, 69, 74, 81, 83, 85, 86, 87, 89, 90, 91, 91]
```

2026-11-08 63 → 2026-11-30 91（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4ea17992daaa` · [字段定义](../../DATASET.md)*
