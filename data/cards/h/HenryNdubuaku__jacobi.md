# HenryNdubuaku/jacobi

⭐ 304 · Rust · Apache-2.0 · 推送 2026-12-03 · [GitHub](https://github.com/HenryNdubuaku/jacobi) · [官网](https://henryndubuaku.github.io/jacobi/) · 个人维护

**面向 Rust 开发者的 ML 框架：PyTorch 风格 API，经 XLA/PJRT 编译**

以 Rust 编写的机器学习框架，经 XLA/PJRT 编译以在 CPU、GPU（CUDA、ROCm）、TPU 上运行，并在 Apple Silicon 上提供 AMX/SME2 与 Metal 加速。前身是 2023 年的 JAX 框架 Nanodl，后逐步将 Python 接口替换为 Rust 直接对接 XLA。提供 `#[module]` 宏等 PyTorch 风格接口，与 Hugging Face、ONNX、Safetensors、NumPy、Candle 等生态集成，README 附基准测试脚本与引用条目，并提供 llms.txt 供 AI 编码助手读取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Rust 编写，API 风格对齐 PyTorch，编译路径为 XLA/PJRT
- 支持 CPU、GPU（CUDA、ROCm）、TPU，Apple Silicon 上有 AMX/SME2 与 Metal 加速
- 与 Hugging Face、ONNX、Safetensors、NumPy、Candle 集成
- 提供 benchmark.sh 复现与 JAX/PyTorch/Burn/dfdx/MLX 的基准对照

## 适用场景

- 在 Rust 项目中训练与推理 Transformer 模型
- 在多类硬件（CUDA/ROCm/TPU/Apple Silicon）上运行同一份模型代码
- 加载 Hugging Face 生态的模型权重与格式

## 场景标签

`模型训练` `推理引擎` · 领域:训练与推理

## 证据(README 行号)

> L15: A machine learning framework for Rust compiled via XLA/PJRT to CPUs, GPUs (CUDA, ROCm), and TPUs, with native AMX/S
> L16: Jacobi feels like PyTorch, compiles like JAX, and integrates with the ML ecosystem (Hugging Face, ONNX, Safetensors

## 星数曲线

```mermaid
xychart-beta
    title "HenryNdubuaku/jacobi 星数(近 3 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-05"]
    y-axis "stars" 303 --> 306
    line [305, 304, 304]
```

2026-11-29 305 → 2026-12-05 304（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `2795a8403a36` · [字段定义](../../DATASET.md)*
