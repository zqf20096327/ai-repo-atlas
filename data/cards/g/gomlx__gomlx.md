# gomlx/gomlx

⭐ 1,707 · Go · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/gomlx/gomlx) · 个人维护

**Go 语言的机器学习与数学框架：训练/微调/推理模型**

GoMLX 是面向 Go 的机器学习与通用数学库及工具集，定位类似 PyTorch/Jax/TensorFlow 的 Go 版本，可用于训练、微调、修改和组合模型，并读取 HuggingFace 上的模型。它定义统一的 backend API，内置纯 Go 后端（可编译到 WASM）、基于 OpenXLA 的 xla 后端（JIT 编译到 CPU/GPU/TPU，支持 Shardy 分布式）、ONNX Runtime 后端，以及实验性的纯 Go CUDA、Apple MPS/MLX 后端；提供可微分算子、训练时指标绘图 UI、PEFT/LoRA 微调等组件。README 含训练与推理示例及教程链接。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多后端架构：纯 Go（WASM 可用）、OpenXLA、ONNX Runtime、实验性纯 Go CUDA 与 Apple MPS/MLX
- 支持多 TPU/GPU 分布式执行（XLA Shardy）
- PEFT/LoRA 微调：import 即注入低秩适配器，支持多适配器切换
- 支持 GGML/GGUF 全部 12 种量化格式（GPU 反量化 + cuBLAS Tensor Core prefill）

## 适用场景

- 在 Go 项目中训练和微调机器学习模型
- 在浏览器（WASM）中运行模型推理
- 加载 HuggingFace 模型做文本生成、NER、图像分割等推理
- 尝试新优化器、正则化器等非常规研究想法

## 场景标签

`模型训练` `微调` `模型量化` · 领域:训练与推理

## 证据(README 行号)

> L20: **GoMLX** is an easy-to-use set of Machine Learning and generic math libraries and tools.
> L21: It can be seen as a **PyTorch/Jax/TensorFlow for Go**.

## 星数曲线

```mermaid
xychart-beta
    title "gomlx/gomlx 星数(近 23 点)"
    x-axis ["2026-11-08", "2026-11-10", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-19", "2026-11-20", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 1665 --> 1710
    line [1668, 1669, 1672, 1674, 1676, 1678, 1680, 1682, 1683, 1686, 1687, 1690, 1691, 1692, 1695, 1697, 1696, 1698, 1700, 1704, 1705, 1707, 1707]
```

2026-11-08 1,668 → 2026-12-08 1,707（+39）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 mid · 依据 README sha `ca5243f79ebc` · [字段定义](../../DATASET.md)*
