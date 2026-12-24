# eaplatanios/ryft

⭐ 28 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/eaplatanios/ryft) · [官网](https://platanios.ai/ryft/) · 个人维护

**Rust 数值计算与机器学习框架：自动微分+JIT 编译**

受 JAX 启发的 Rust 框架，提供函数追踪（tracing）、自动微分、批处理与即时编译（JIT）；可将通用 Rust 函数追踪并编译到 CPU/GPU/TPU，无需 Python 运行时。由多个 crate 组成（core/macros/optimizers/checkpoints/xla/mlir/pjrt/kernels/cuda/rocm 等），通过 feature flags 选择后端与设备插件；支持 safetensors 权重导入、检查点恢复训练、AdamW 等优化器，以及用 #[kernel] 编写自定义 GPU 内核。安装方式为 cargo add ryft。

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

- 追踪通用 Rust 函数并编译为 CPU/GPU/TPU 程序，无需 Python 运行时
- 自动微分支持按字段读取梯度（gradients.weight 等）
- XLA/StableHLO/MLIR/PJRT 编译路径，编译产物可复用
- 自定义 GPU 内核：cuTile、Mosaic、Triton，及 CUDA/HIP 流启动

## 适用场景

- 在纯 Rust 项目中训练与推理神经网络模型
- 对数值函数求梯度并做批量编译执行
- 编写并编译面向 NVIDIA/AMD GPU 的自定义内核
- 在无 Python 依赖的环境下部署编译后的计算程序

## 场景标签

 · 领域:机器学习/数值计算框架

## 证据(README 行号)

> L14: Ryft is a Rust framework for numerical computing and machine learning. Like [JAX][jax], it lets you compose automat
> L132: - **`xla`** adds [`ryft::xla`][ryft-xla] for placement and compilation, [`ryft::mlir`][ryft-mlir] for building and

## 星数曲线

```mermaid
xychart-beta
    title "eaplatanios/ryft 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 18 --> 29
    line [19, 20, 22, 23, 25, 28, 28]
```

2026-11-25 19 → 2026-12-24 28（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `2c2751eb47e3` · [字段定义](../../DATASET.md)*
