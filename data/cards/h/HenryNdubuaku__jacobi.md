# HenryNdubuaku/jacobi

⭐ 305 · Rust · Apache-2.0 · 推送 2026-11-28 · [GitHub](https://github.com/HenryNdubuaku/jacobi) · [官网](https://henryndubuaku.github.io/jacobi/) · 个人维护

**Rust 机器学习框架：类 PyTorch 体验，经 XLA/PJRT 编译到 CPU/GPU/TPU**

由个人开发者维护的 Rust 机器学习框架，前身为 JAX 框架 Nanodl，后逐步将 Python 接口替换为直接对接 XLA 的 Rust 接口。提供 #[module] 宏定义模型结构、纯 Rust 的 pmap/shard_map 分布式并行，集成 Hugging Face、ONNX、Safetensors、NumPy、Candle。通过 cargo 安装，附带 mlp/cnn/vit 等示例、notebooks 与 benchmark.sh 复现脚本。README 含基准测试数据，标注部分后端在特定硬件上不支持。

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

- #[module] 宏定义模型，配置字段自动透传
- 纯 Rust pmap/shard_map 分布式并行，无 Python 开销
- 经 XLA/PJRT 编译到 CPU、GPU（CUDA/Metal/ROCm）与 TPU
- 与 Hugging Face、ONNX、Safetensors、NumPy、Candle 集成

## 适用场景

- 在 Rust 项目中定义与训练神经网络模型
- 在多 GPU 集群上做数据/专家并行训练与推理
- 复现 README 提供的基准测试流程

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L9: A machine learning framework for Rust compiled via XLA/PJRT to CPUs, GPUs (CUDA, Metal, ROCm), and TPUs.
> L10: Jacobi feels like PyTorch, compiles like JAX, and integrates with the ML ecosystem (Hugging Face, ONNX, Safetensors


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `6630258cbb78` · [字段定义](../../DATASET.md)*
