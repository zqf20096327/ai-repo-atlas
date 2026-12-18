# intel/neural-compressor

⭐ 2,738 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/intel/neural-compressor) · [官网](https://intel.github.io/neural-compressor/) · 组织维护

**面向开发者的深度学习模型低比特量化与压缩库**

Intel 开源的 Python 模型压缩库，为 PyTorch 与 JAX 提供权重仅量化、FP8 量化、MX/NVFP4 量化、量化感知训练与量化感知蒸馏等技术，并为 JAX 提供静态/动态量化（含 SmoothQuant）。通过集成 AutoRound 支持 LLaMA、Qwen、DeepSeek 等大语言与视觉语言模型的量化。对 Intel 各类硬件提供广泛测试支持，AMD/ARM CPU 与 NVIDIA GPU 为有限测试。安装方式以 pip 为主，另有 Docker 镜像用于 HPU 环境。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 Weight-Only、FP8、MX/NVFP4、QAT、量化感知蒸馏等多种压缩技术
- 通过 AutoRound 集成对 LLM 与 VLM（LLaMA/Qwen/DeepSeek/Flux 等）做低精度量化
- 支持无模型加载的 checkpoint 直接量化（RTN，model-free 模式）
- 提供 PyTorch 与 JAX 两套扩展 API 及文档体系

## 适用场景

- 把本地部署的 LLM 量化到 INT4/MXFP4 以降低显存占用
- 在 Intel Gaudi/CPU/GPU 上做 FP8 量化推理
- 训练流程中引入量化感知训练与蒸馏

## 场景标签

`模型量化` · 领域:训练与推理

## 证据(README 行号)

> L2:  An open-source Python library supporting popular model compression techniques on mainstream deep learning framework
> L14: Intel® Neural Compressor aims to provide popular model compression techniques such as Weight-Only Quantization, FP8
> L19: * Support a wide range of Intel hardware such as Intel Gaudi AI Accelerators, Intel Core Ultra Processors, Intel Xe

## 星数曲线

```mermaid
xychart-beta
    title "intel/neural-compressor 星数(近 10 点)"
    x-axis ["2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-27", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-17", "2026-12-18"]
    y-axis "stars" 2730 --> 2739
    line [2732, 2731, 2733, 2734, 2735, 2734, 2735, 2737, 2738, 2738]
```

2026-11-19 2,732 → 2026-12-18 2,738（+6）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `a4fc3acb5525` · [字段定义](../../DATASET.md)*
