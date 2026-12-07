# pytorch/TensorRT

⭐ 3,026 · Python · BSD-3-Clause · 推送 2026-12-06 · [GitHub](https://github.com/pytorch/TensorRT) · [官网](https://pytorch.org/TensorRT) · 组织维护

**把 PyTorch 模型编译到 TensorRT 以加速 NVIDIA GPU 推理**

Torch-TensorRT 为 PyTorch 模型提供基于 TensorRT 的编译路径，支持两种用法：在 torch.compile 处直接使用，或通过 export 式工作流将优化后的模块序列化，部署于 PyTorch 或 libtorch（C++，无 Python 依赖）。稳定版发布在 PyPI，nightly 版发布在 PyTorch 包索引，也可直接使用 NVIDIA NGC PyTorch 容器。Linux x86-64/SBSA GPU 支持，Windows 仅支持 Dynamo，Jetson 需源码编译（JetPack-4.4+）。维护方提供 6 个月弃用迁移期。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 一行 torch.compile 接入 TensorRT 编译
- export 式工作流可序列化优化模块并部署到 C++/libtorch
- 支持 FP8 推理与扩散模型、LLM 优化（资源文档列出）
- 随 NVIDIA NGC PyTorch 容器分发，含依赖与示例 notebook

## 适用场景

- 加速 PyTorch 模型在 NVIDIA GPU 上的推理延迟
- 把优化后的模型部署到 C++ 生产环境
- 在 Jetson 设备上从源码编译部署模型
- 优化 Hugging Face LLM 或扩散模型的推理

## 场景标签

 · 领域:深度学习推理优化工具

## 证据(README 行号)

> L13: Torch-TensorRT brings the power of TensorRT to PyTorch. Accelerate inference latency by up to 5x compared to eager 
> L43: If you want to optimize your model ahead-of-time and/or deploy in a C++ environment, Torch-TensorRT provides an exp

## 星数曲线

```mermaid
xychart-beta
    title "pytorch/TensorRT 星数(近 14 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-26", "2026-11-27", "2026-12-02", "2026-12-05", "2026-12-07"]
    y-axis "stars" 3016 --> 3027
    line [3017, 3021, 3022, 3023, 3022, 3020, 3019, 3018, 3020, 3022, 3023, 3025, 3026, 3026]
```

2026-11-07 3,017 → 2026-12-07 3,026（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `4c199f81b560` · [字段定义](../../DATASET.md)*
