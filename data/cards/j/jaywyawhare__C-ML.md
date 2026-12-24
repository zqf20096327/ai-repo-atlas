# jaywyawhare/C-ML

⭐ 123 · C · NOASSERTION · 推送 2026-12-24 · [GitHub](https://github.com/jaywyawhare/C-ML) · [官网](https://jaywyawhare.github.io/C-ML/) · 个人维护

**纯 C11 编写的机器学习库：张量、训练与 LLM 推理**

从零用 C11 实现的机器学习库，无必需依赖。覆盖张量与 autograd、28 种层、11 种优化器、分布式训练（DDP、流水线/张量并行）、可将算子融合并生成 GPU 内核（PTX、SPIR-V、WGSL、MSL）的编译器、LLaMA 7B–70B 推理（LoRA/QLoRA、Flash Attention、KV cache、MoE 等），以及 GGUF/ONNX/SafeTensors 模型读写与 int8/int4/NF4 量化。支持 CMake 源码构建和 CFFI Python 绑定（PyTorch 风格 API）。许可证为非商业的 DBaJ-NC-CFL。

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

- 零必需依赖，纯 C11 实现，覆盖 28 种层与 11 种优化器
- 编译器生成 PTX/SPIR-V/WGSL/MSL GPU 内核，AOT 与 JIT
- LLaMA 7B–70B 推理与 GGUF/ONNX/SafeTensors 模型 I/O 及量化
- CFFI Python 绑定，PyTorch 风格 API 与 NumPy 互操作

## 适用场景

- 在无 Python 依赖的环境训练和推理神经网络
- 在 CPU 与多类 GPU 后端运行 LLaMA 类模型推理
- 学习编译器、autograd 与分布式训练的底层实现

## 场景标签

`推理引擎` `微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L24: C-ML is a machine learning library written from scratch in C11. It covers
> L27: LLM inference, and model I/O for GGUF, ONNX and SafeTensors. It has no required

## 星数曲线

```mermaid
xychart-beta
    title "jaywyawhare/C-ML 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-28", "2026-12-06", "2026-12-16", "2026-12-24"]
    y-axis "stars" 119 --> 124
    line [120, 121, 122, 123, 123]
```

2026-11-25 120 → 2026-12-24 123（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `b555540bd636` · [字段定义](../../DATASET.md)*
