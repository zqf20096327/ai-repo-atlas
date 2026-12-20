# jaywyawhare/C-ML

⭐ 123 · C · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/jaywyawhare/C-ML) · [官网](https://jaywyawhare.github.io/C-ML/) · 个人维护

**纯 C11 编写的机器学习库：张量、训练与 LLM 推理**

从零用 C11 实现的机器学习库，覆盖张量与 autograd、28 种层、11 种优化器、13 种损失与分布式训练（DDP、流水线/张量并行），内置融合算子并生成 PTX/SPIR-V/WGSL/MSL GPU 内核的编译器，以及 LLaMA 7B–70B 的推理能力（LoRA/QLoRA、Flash Attention、KV cache、投机解码、连续批处理服务器），支持 GGUF/ONNX/SafeTensors 模型读写与 int8/int4/NF4 量化。无必需依赖，提供 CFFI Python 绑定与 PyTorch 风格 API；非商业许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 28 种层与 11 种优化器、13 种损失、8 种学习率调度器
- 编译器支持算子融合与代码生成到 C/PTX/SPIR-V/WGSL/MSL，含 AOT 与 JIT
- LLaMA 7B–70B 推理：LoRA/QLoRA、Flash Attention、MoE、投机解码、连续批处理服务器
- GGUF/ONNX/SafeTensors 模型 I/O 与 int8/int4/NF4 量化

## 适用场景

- 在无依赖约束的 C 环境中训练和推理神经网络
- 加载 GGUF/ONNX/SafeTensors 模型做本地 LLM 推理
- 通过 Python 绑定用 PyTorch 风格 API 做实验

## 场景标签

`微调` `模型量化` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L24: C-ML is a machine learning library written from scratch in C11. It covers
> L26: fuses ops and emits GPU kernels (PTX, SPIR-V, WGSL, MSL), distributed training,
> L27: LLM inference, and model I/O for GGUF, ONNX and SafeTensors. It has no required

## 星数曲线

```mermaid
xychart-beta
    title "jaywyawhare/C-ML 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-11-25", "2026-11-28", "2026-12-06", "2026-12-16", "2026-12-20"]
    y-axis "stars" 118 --> 124
    line [119, 120, 121, 122, 123, 123]
```

2026-11-21 119 → 2026-12-20 123（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-18 · 置信度 high · 依据 README sha `c24353bfbb8f` · [字段定义](../../DATASET.md)*
