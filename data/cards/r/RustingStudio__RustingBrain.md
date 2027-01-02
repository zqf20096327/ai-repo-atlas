# RustingStudio/RustingBrain

⭐ 12 · Rust · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/RustingStudio/RustingBrain) · 个人维护

**Rust 深度学习库：训练与运行 CPU/CUDA 神经网络**

Rust 编写的神经网络构建、训练与推理库：提供 Network 回归/分类 API 与 TransformerLm 解码器语言模型 API，支持稠密网络与 GQA、latent attention、Gated DeltaNet、MoE 等混合层组合。CPU 与 CUDA 构建无需 Python 或 C++ 编译步骤，CUDA kernel 通过 NVRTC 在启动时编译；支持多 GPU 同步数据并行、混合精度、梯度累积、LoRA 与断点续训；可加载 FLUX/Stable Diffusion 等权重生成图像，并支持 ONNX 导入导出与 Hugging Face tokenizer。TPU 后端为实验性且硬件验证尚未完成。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- CPU/CUDA/Metal 后端，多 GPU 同步数据并行（可选 nccl）
- decoder-only 语言模型训练与 KV cache 流式生成
- 加载 FLUX、FLUX.2、Stable Diffusion、Wan 2.2 权重做文生图
- ONNX 导入导出与 Hugging Face tokenizer/checkpoint 加载

## 适用场景

- 用纯 Rust 训练稠密或混合架构的语言模型
- 在 NVIDIA GPU 上做单机双卡数据并行训练
- 加载图像生成模型权重跑文生图管线
- 在 Rust 项目中做 ONNX 模型导入导出

## 场景标签

`图像生成` `微调` `模型训练` · 领域:内容生成

## 证据(README 行号)

> L3: Build, train and run neural networks in Rust. RustingBrain provides a
> L5: decoder-only language models, and pipelines for image and video generation.
> L61: |CUDA|NVIDIA GPU training and inference with the `cuda` feature.|

## 星数曲线

```mermaid
xychart-beta
    title "RustingStudio/RustingBrain 星数(近 3 点)"
    x-axis ["2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 10 --> 13
    line [11, 12, 12]
```

2026-12-31 11 → 2027-01-02 12（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `cb68c7451f4d` · [字段定义](../../DATASET.md)*
