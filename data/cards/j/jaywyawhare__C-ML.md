# jaywyawhare/C-ML

⭐ 123 · C · NOASSERTION · 推送 2026-12-25 · [GitHub](https://github.com/jaywyawhare/C-ML) · [官网](https://jaywyawhare.github.io/C-ML/) · 个人维护

**纯 C11 编写的机器学习库：张量、autograd、编译器与 GPU 后端**

从零用 C11 实现的机器学习库，包含张量、autograd、常见层与优化器，以及能做算子融合并生成 CPU/GPU 内核的编译器；可训练小模型、从 GGUF 文件运行 LLaMA、读取 ONNX 与 SafeTensors，并支持 int8/int4/NF4 量化。仅需 C 编译器与 CMake 即可构建，安装了 LLVM/BLAS 会被启用；提供遵循 PyTorch 风格 API 的 Python 绑定（通过 cffi 构建）。后端中 CPU 与 Metal、WebGPU 经硬件测试，CUDA/ROCm 等仅通过编译验证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 零依赖：仅需 C 编译器与 CMake，可选启用 LLVM/BLAS
- 模型 I/O 支持 GGUF、SafeTensors、ONNX、PyTorch checkpoints 及量化格式
- 编译器支持算子融合与生成 C、PTX、SPIR-V、WGSL、MSL 内核
- 训练组件含 11 种优化器、14 种损失、DDP 与流水线/张量并行

## 适用场景

- 不依赖 Python 生态在纯 C 环境中训练小型模型
- 从 GGUF 文件本地运行 LLaMA 类模型
- 在 Apple silicon 或 WebGPU 设备上运行 GPU 推理

## 场景标签

`模型量化` `推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L24: C-ML is a machine learning library written from scratch in C11. It has tensors,
> L26: generates CPU and GPU kernels. It can train small models, run LLaMA from a GGUF

## 星数曲线

```mermaid
xychart-beta
    title "jaywyawhare/C-ML 星数(近 5 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-06", "2026-12-16", "2026-12-26"]
    y-axis "stars" 119 --> 124
    line [120, 121, 122, 123, 123]
```

2026-11-27 120 → 2026-12-26 123（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `e36da3d4f046` · [字段定义](../../DATASET.md)*
