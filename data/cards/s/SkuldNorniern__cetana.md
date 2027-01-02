# SkuldNorniern/cetana

⭐ 16 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/SkuldNorniern/cetana) · 个人维护

**Rust 神经网络训练与运行库，提供 PyTorch 风格 API**

用 Rust 编写的训练与运行神经网络的库：提供 PyTorch 风格的 eager API，以及 JAX 风格的 grad、vmap、jit 等函数变换。模块覆盖 nn（线性层、卷积、注意力、LSTM/GRU、LoRA、KV cache）、优化器（SGD/Adam(W)/Lion 等）、分布式训练（DDP、ZeRO、FSDP、张量与流水线并行）、safetensors 检查点，并支持加载 Llama 与 Qwen 权重。通过 cargo 构建源码使用，GPU 支持经由 ZenGPU（HIP/CUDA/Vulkan）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- PyTorch 风格 eager API 加 JAX 风格 grad/vmap/jit
- 分布式训练支持 DDP、ZeRO、FSDP、张量与流水线并行
- 支持从 Hugging Face 加载 Llama 与 Qwen 权重
- GPU 后端为 ZenGPU（HIP、CUDA、Vulkan），支持 CPU

## 适用场景

- 在 Rust 项目中训练神经网络模型
- 本地加载并运行 Llama/Qwen 权重做文本生成
- 需要多机/多卡分布式训练的场景

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L3: Rust library for training and running neural networks. PyTorch-like eager API plus JAX-style `grad`, `vmap` and `jit
> L30: - `nn`: linear, conv, norms, attention, LSTM/GRU, LoRA, KV cache and `generate`.

## 星数曲线

```mermaid
xychart-beta
    title "SkuldNorniern/cetana 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-03 16 → 2027-01-02 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `9e2f8f436dc1` · [字段定义](../../DATASET.md)*
