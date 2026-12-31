# eaplatanios/ryft

⭐ 31 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/eaplatanios/ryft) · [官网](https://platanios.ai/ryft/) · 个人维护

**Rust 数值计算与 ML 框架： tracing、自动微分与 JIT 编译**

Rust 编写的数值计算与机器学习框架，对标 JAX 的用法：对通用 Rust 函数做 tracing、自动微分、batching 与即时编译，编译产物可在 CPU、GPU、TPU 上运行且无需 Python 运行时。crate 按 feature 划分：默认启用 XLA，可选 checkpoints、datasets、optimizers、zarr、object-store、hugging-face、cuda/rocm、triton、mosaic 等；支持从 safetensors 导入预训练权重、checkpoint 恢复训练，并可通过 #[kernel] 编写自定义 GPU kernel。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- trace 通用 Rust 函数并经 XLA/JIT 编译到 CPU、GPU、TPU，无需 Python 运行时
- 自动微分、batching 与梯度按字段结构访问（如 gradients.weight）
- safetensors 权重导入、checkpoint 保存恢复与数据集加载（JSON Lines/Parquet/Arrow）
- feature flags 覆盖 CUDA/ROCm/TPU/Neuron/Metal 设备插件与 cuTile/Mosaic/Triton kernel 编译器

## 适用场景

- 在 Rust 项目里做张量运算、求导和模型训练
- 不用 Python 环境把训练或推理函数编译到 GPU/TPU 上执行
- 用 Rust 编写并编译自定义 NVIDIA GPU kernel
- 从 Hugging Face 导入权重并断点续训

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L14: Ryft is a Rust framework for numerical computing and machine learning. Like [JAX][jax], it lets you compose automat
> L63: transformations and macros. It enables XLA by default. Other features add datasets, checkpointing, optimizers and k
> L135: - **`xla`** adds [`ryft::xla`][ryft-xla] for placement and compilation, [`ryft::mlir`][ryft-mlir] for building and

## 星数曲线

```mermaid
xychart-beta
    title "eaplatanios/ryft 星数(近 9 点)"
    x-axis ["2026-12-01", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-27", "2026-12-28", "2026-12-31"]
    y-axis "stars" 18 --> 32
    line [19, 20, 22, 23, 25, 28, 30, 31, 31]
```

2026-12-01 19 → 2026-12-31 31（+12）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7e9fb29781dd` · [字段定义](../../DATASET.md)*
