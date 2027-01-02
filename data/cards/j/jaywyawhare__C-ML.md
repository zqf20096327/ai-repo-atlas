# jaywyawhare/C-ML

⭐ 123 · C · NOASSERTION · 推送 2026-12-30 · [GitHub](https://github.com/jaywyawhare/C-ML) · [官网](https://jaywyawhare.github.io/C-ML/) · 个人维护

**C11 从零实现的机器学习库：张量/autograd/编译器**

用 C11 从零编写的机器学习库，提供张量、autograd、常见层与优化器，以及将算子融合并生成 CPU/GPU 内核的编译器。可训练小型模型、从 GGUF 文件运行 LLaMA，并读取 ONNX 与 SafeTensors。仅需 C 编译器与 CMake，LLVM 与 BLAS 在已安装时被使用。提供 Python 绑定（API 沿用 PyTorch），通过 git clone + CMake 构建，或 pip 本地安装。非商业许可（DBaJ-NC-CFL）。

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

- 纯 C11 实现，零依赖，仅需 C 编译器与 CMake
- 编译器支持算子融合与生成 C/PTX/SPIR-V/WGSL/MSL 内核，AOT 与 JIT
- 模型 I/O 支持 GGUF、SafeTensors、ONNX、PyTorch checkpoints 及 int8/int4/NF4 量化
- 11 种优化器、14 种损失、8 种调度器，DDP 与流水线/张量并行

## 适用场景

- 在无第三方依赖的 C 环境中训练小型模型
- 从 GGUF 文件本地运行 LLaMA 类模型
- 通过 Python 绑定以 PyTorch 风格 API 编写训练代码

## 场景标签

`推理引擎` `模型训练` · 领域:训练与推理

## 证据(README 行号)

> L24: C-ML is a machine learning library written from scratch in C11. It has tensors,
> L26: generates CPU and GPU kernels. It can train small models, run LLaMA from a GGUF

## 星数曲线

```mermaid
xychart-beta
    title "jaywyawhare/C-ML 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-06", "2026-12-16", "2027-01-02"]
    y-axis "stars" 120 --> 124
    line [121, 122, 123, 123]
```

2026-12-03 121 → 2027-01-02 123（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `99c4b9a305df` · [字段定义](../../DATASET.md)*
