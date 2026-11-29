# kindlingai/gr8

⭐ 91 · Cuda · MIT · 推送 2026-11-28 · [GitHub](https://github.com/kindlingai/gr8) · 组织维护

**面向消费级硬件本地 AI 的从零 CUDA 推理引擎**

gr8 是用 CUDA 从零编写的推理引擎，不依赖 vLLM、PyTorch 或 NCCL，在 1–6 台 DGX Spark（GB10）盒子或 RTX 5090 上运行 GLM-5.3、GLM-5.3-Flash、DeepSeek-V4.1-Flash、Qwen3.8-Flash-Next、Inkling-2-Mini 等模型，首盒提供 OpenAI 兼容 API。核心机制包括混合精度 int4 KV 压缩（RoPE 保持 BF16、Hadamard 旋转 INT4）、张量并行、模型秒级切换，以及 Web 监控页 Kindling dash。各模型以 Docker recipe 镜像形式部署。当前为 Beta 发布。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 从零 CUDA 实现，服务时不用 vLLM/PyTorch/NCCL
- OpenAI 兼容 API 与多模型秒级切换
- 混合精度 int4 KV 压缩（Hadamard 旋转 + 张量核解码）
- Kindling dash 网页监控与模型控制

## 适用场景

- 在 DGX Spark 集群上本地部署大模型服务
- 消费级 GPU（RTX 5090）上运行量化模型
- 多盒张量并行跑 1M 级长上下文模型

## 场景标签

`推理引擎` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L1: # gr8: a CUDA inference engine for DGX Spark
> L10: the model, see below), with an OpenAI-compatible API on the first box. gr8 is written from scratch in CUDA and uses
> L11: vLLM, PyTorch or NCCL at serve time. *Beta release. If you run it, please tell us what breaks:

## 星数曲线

```mermaid
xychart-beta
    title "kindlingai/gr8 星数(近 11 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-21", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-29"]
    y-axis "stars" 61 --> 93
    line [63, 69, 74, 81, 83, 85, 86, 87, 89, 90, 91]
```

2026-11-08 63 → 2026-11-29 91（+28）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `ec7fddebcb00` · [字段定义](../../DATASET.md)*
