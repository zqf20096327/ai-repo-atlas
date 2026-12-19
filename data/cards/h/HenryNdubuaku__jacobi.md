# HenryNdubuaku/jacobi

⭐ 308 · Rust · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/HenryNdubuaku/jacobi) · [官网](https://henryndubuaku.github.io/jacobi/) · 个人维护

**Rust 机器学习框架：XLA 编译，PyTorch 风格 API**

用 Rust 编写的机器学习框架，通过 XLA/PJRT 编译到 CPU、GPU（CUDA、ROCm）与 TPU，并在 Apple Silicon 上提供 AMX/SME2 与 Metal 加速。API 风格参照 PyTorch，集成 Hugging Face、ONNX、Safetensors、NumPy、Candle 等生态。前身是 2023 年的 JAX 框架 Nanodl，后将 Python 接口替换为 Rust。内置 EfficientAdamW 优化器，面向显存与通信受限的大规模训练场景，README 给出基准测试与吞吐数据，通过 cargo 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 XLA/PJRT 编译到 CPU/GPU（CUDA、ROCm）/TPU
- Apple Silicon 上支持 AMX/SME2 与 Metal 加速
- 集成 Hugging Face、ONNX、Safetensors、NumPy、Candle
- EfficientAdamW 优化器可削减约 99% 优化器状态

## 适用场景

- 在 Rust 项目中构建和训练神经网络模型
- 在多 GPU/多节点上训练大规模 MoE 模型
- 在 Apple Silicon 设备上进行本地加速计算

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L15: A machine learning framework for Rust compiled via XLA/PJRT to CPUs, GPUs (CUDA, ROCm), and TPUs, with native AMX/S
> L16: Jacobi feels like PyTorch, compiles like JAX, and integrates with the ML ecosystem (Hugging Face, ONNX, Safetensors

## 星数曲线

```mermaid
xychart-beta
    title "HenryNdubuaku/jacobi 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-11-30", "2026-12-18", "2026-12-19"]
    y-axis "stars" 303 --> 309
    line [305, 304, 307, 308]
```

2026-11-29 305 → 2026-12-19 308（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `dba6d30c2294` · [字段定义](../../DATASET.md)*
