# edwardyehuang/iSeg

⭐ 18 · Python · MIT · 推送 2026-12-13 · [GitHub](https://github.com/edwardyehuang/iSeg) · 个人维护

**基于 Keras 3 + JAX 的语义分割模型库**

iSeg 提供语义分割模型的训练与推理实现，支持 Modern ResNet、Swin Transformer、ConvNeXt、EVA02 等十余种 backbone，权重可下载。JAX 版基于 Keras 3，另保留 TensorFlow 2.15 传统分支；支持混合精度、确定性结果、GPU/TPU Pod 训练，并提供按 batch 与设备数自动推导数据/模型并行 mesh 的机制。安装依赖 Conda 环境，Linux NVIDIA GPU 需 CUDA-12 兼容驱动。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持十余种语义分割 backbone，输入尺寸不受限
- JAX 实现与 TensorFlow 2.15 传统分支并存
- 支持 GPU（≤8 卡）与 TPU/TPU Pod 训练推理
- 自动混合并行 mesh（数据并行/模型并行）

## 适用场景

- 训练和部署语义分割模型
- 在 TPU Pod 上做多卡/多设备训练
- 复现 CAR 等分割相关论文实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L1: ## iSeg : A Keras 3 + JAX Library for Semantic Segmentation
> L64: - [x] Training and inference on GPU <= 8
> L73: * JAX port: Python 3.12, JAX 0.12.1, Keras 3.16.0, TensorFlow CPU 2.22.0, and Orbax 0.12.4. Use the exact installat

## 星数曲线

```mermaid
xychart-beta
    title "edwardyehuang/iSeg 星数(近 2 点)"
    x-axis ["2026-11-25", "2026-12-24"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-25 18 → 2026-12-24 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `3c1f5ebd4366` · [字段定义](../../DATASET.md)*
