# Jim137/qkan

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/Jim137/qkan) · [官网](https://qkan.jimq.cc) · 个人维护

**为研究者提供量子启发 KAN 网络的 PyTorch 实现库**

论文《Quantum Variational Activation Functions Empower Kolmogorov-Arnold Networks》的官方实现库，提供 QKAN 模型层、数据集生成工具与多种量子线路求解器：默认 exact 基 CPU/通用 GPU 路径，另有 flash/cute/cutile/cutn（NVIDIA GPU）、flydsl（AMD ROCm）、mlx（Apple silicon）与 qml（PennyLane 演示）等求解器。支持 BF16/FP8 混合精度、专用优化器、激活检查点、CUDA graph 训练与推理加速，示例覆盖函数拟合、分类与生成建模。pip 安装，GPU 求解器需按平台安装对应 extra。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多种硬件求解器：CUDA/Triton、ROCm FlyDSL、Apple MLX、PennyLane 演示
- BF16/FP8 混合精度与 FP8 预缩放状态检查点
- QKAN 专用优化器、激活检查点、Triton 融合 epilogue 与 CUDA graph 训练步
- 支持节点可视化、剪枝与层扩展

## 适用场景

- 用 QKAN 做函数拟合、分类或生成建模实验
- 在 NVIDIA/AMD/Apple GPU 上加速量子启发激活函数的训练与推理
- 复现论文中的 KAN 变体基准并对比不同求解器

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L18: This is the official repository for the paper:
> L23: We provide a PyTorch implementation of QKAN with:
> L87: Here's a minimal working example for function fitting using QKAN:

## 星数曲线

```mermaid
xychart-beta
    title "Jim137/qkan 星数(近 4 点)"
    x-axis ["2026-11-12", "2026-11-28", "2026-11-29", "2026-12-11"]
    y-axis "stars" 31 --> 35
    line [32, 33, 34, 34]
```

2026-11-12 32 → 2026-12-11 34（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `6190f3199b87` · [字段定义](../../DATASET.md)*
