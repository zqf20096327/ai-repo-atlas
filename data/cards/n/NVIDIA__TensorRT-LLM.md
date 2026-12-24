# NVIDIA/TensorRT-LLM

⭐ 15,359 · Python · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/NVIDIA/TensorRT-LLM) · [官网](https://nvidia.github.io/TensorRT-LLM) · 组织维护

**NVIDIA GPU 上优化 LLM 与视觉生成模型推理的开源库**

TensorRT LLM 提供面向 LLM 与视觉生成（Visual Gen）模型推理优化的开源库：包含针对 attention、GEMM、MoE 等常见操作的定制内核，以及 Prefill-Decode 分离、Wide Expert Parallelism、投机解码等运行时优化，并提供 Python API 用于定义模型与构建 Python/C++ 推理运行时。面向在 NVIDIA GPU 上部署模型推理服务的开发者，README 主体由技术博客索引与新闻列表构成，未含安装步骤。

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

- 提供 Python API 定义 LLM 并构建 Python/C++ 推理运行时
- 包含 attention、GEMM、MoE 等常见操作的定制内核
- 支持投机解码、KV Cache 压缩、Prefill-Decode 分离等运行时优化
- 支持扩散模型视觉生成与 Blackwell/Jetson 等硬件

## 适用场景

- 在 NVIDIA GPU 上部署大模型推理服务
- 优化 MoE 与长上下文模型的推理吞吐
- 在 Jetson 边缘设备上部署 LLM

## 场景标签

`推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L2:  TensorRT LLM optimizes inference for LLMs and Visual Gen models with specialized kernels for common operations, an 
> L286: TensorRT LLM is an open-sourced library for optimizing LLM and Visual Gen inference. It provides state-of-the-art 

## 星数曲线

```mermaid
xychart-beta
    title "NVIDIA/TensorRT-LLM 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 15100 --> 15373
    line [15122, 15134, 15139, 15146, 15151, 15157, 15163, 15179, 15192, 15200, 15204, 15213, 15217, 15235, 15248, 15252, 15257, 15260, 15271, 15276, 15289, 15299, 15308, 15315, 15329, 15341, 15351]
```

2026-11-25 15,122 → 2026-12-24 15,351（+229）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `1d36e7a69071` · [字段定义](../../DATASET.md)*
