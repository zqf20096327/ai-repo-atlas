# NVIDIA/TensorRT-LLM

⭐ 15,217 · Python · NOASSERTION · 推送 2026-12-08 · [GitHub](https://github.com/NVIDIA/TensorRT-LLM) · [官网](https://nvidia.github.io/TensorRT-LLM) · 组织维护

**在 NVIDIA GPU 上优化并运行 LLM/视觉生成模型推理的库**

TensorRT LLM 是开源的 LLM 与视觉生成模型推理优化库：为 attention、GEMM、MoE 等常见操作提供定制 kernel，运行时层面实现 Prefill-Decode 分离、Wide Expert Parallelism、投机解码、KV Cache 压缩/复用等优化，并提供 Pythonic 框架供用户定义与扩展模型，同时包含构建 Python/C++ 推理运行时的组件。目标用户为在 NVIDIA GPU（含 Blackwell、Jetson AGX Orin 等）上部署推理服务的开发者；其定位是接入与运行模型的推理基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.7 天,年发版 48,421 位贡献者
- 涨星:近 1 天 **+12**(自 20261016 起算)

## 能力要点

- 针对 attention/GEMM/MoE 等操作的定制 kernel
- 运行时优化：Prefill-Decode 分离、专家并行、投机解码
- 提供 Python API 定义 LLM 及 Python/C++ 运行时组件
- 支持视觉生成（扩散模型）与 LLM 两类推理

## 适用场景

- 在 NVIDIA GPU 集群上部署 LLM 推理服务
- 对 DeepSeek/Llama 等开源模型做推理吞吐优化
- 在 Jetson AGX Orin 等边缘设备上部署模型
- 搭配 Triton Inference Server 做 LLM 服务化

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  TensorRT LLM optimizes inference for LLMs and Visual Gen models with specialized kernels for common operations, an 
> L279: TensorRT LLM is an open-sourced library for optimizing LLM and Visual Gen inference. It provides state-of-the-art 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-LLM 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 14910 --> 15240
    line [14937, 15038, 15064, 15072, 15073, 15075, 15079, 15084, 15087, 15101, 15105, 15108, 15113, 15117, 15122, 15134, 15139, 15146, 15151, 15157, 15163, 15179, 15192, 15200, 15204, 15213, 15213]
```

2026-11-07 14,937 → 2026-12-08 15,213（+276）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `c8e0e752cd13` · [字段定义](../../DATASET.md)*
