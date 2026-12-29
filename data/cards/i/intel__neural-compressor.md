# intel/neural-compressor

⭐ 2,748 · Python · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/intel/neural-compressor) · [官网](https://intel.github.io/neural-compressor/) · 组织维护 · 中文 README

**面向深度学习开发者的低比特量化与模型压缩 Python 库**

Intel 开源的 Python 库，为 PyTorch 与 JAX 提供权重仅量化、FP8 量化、MX/NVFP4 量化、量化感知训练与量化感知蒸馏等压缩技术；经 AutoRound 集成支持 LLM/VLM（如 LLaMA、Qwen、DeepSeek 等）多精度格式，并提供 model-free 的 checkpoint 直接量化路径。硬件方面对 Intel Gaudi、Core Ultra、Xeon、Arc 等经广泛测试，AMD/ARM CPU 与 NVIDIA GPU 为有限测试支持。可从 PyPI 按框架依赖安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 INT8/FP8/MXFP8/INT4/MXFP4/NVFP4 等低精度量化类型与稀疏化
- model-free 模式直接量化 checkpoint 权重，无需加载模型（RTN）
- 通过 AutoRound 集成支持 LLaMA、Qwen、DeepSeek、Flux 等 LLM/VLM
- 对 Intel 多类硬件广泛测试，另支持 AMD/ARM CPU 与 NVIDIA GPU（有限测试）

## 适用场景

- 将大语言模型量化为 INT4/MXFP4 等低精度以部署推理
- 在 Intel Gaudi/Xeon 等硬件上做 FP8 量化推理
- 对视觉或语言模型执行量化感知训练与蒸馏

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L2:  An open-source Python library supporting popular model compression techniques on mainstream deep learning framework
> L14: Intel® Neural Compressor aims to provide popular model compression techniques such as Weight-Only Quantization, FP8
> L19: * Support a wide range of Intel hardware such as Intel Gaudi AI Accelerators, Intel Core Ultra Processors, Intel Xe

## 星数曲线

```mermaid
xychart-beta
    title "intel/neural-compressor 星数(近 11 点)"
    x-axis ["2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-17", "2026-12-19", "2026-12-20", "2026-12-24", "2026-12-27", "2026-12-28", "2026-12-29"]
    y-axis "stars" 2733 --> 2749
    line [2735, 2734, 2735, 2737, 2738, 2741, 2742, 2744, 2747, 2748, 2748]
```

2026-11-30 2,735 → 2026-12-29 2,748（+13）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `ee5c6ae409bc` · [字段定义](../../DATASET.md)*
