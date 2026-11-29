# warner-benjamin/optimi

⭐ 131 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/warner-benjamin/optimi) · [官网](https://optimi.benjaminwarner.dev) · 个人维护

**面向 PyTorch 用户的低精度训练优化器库**

optimi 提供 9 种现代优化器的 PyTorch 实现（AdamW、Lion、StableAdamW 等），核心机制包括：通过 Kahan 求和使纯 BFloat16 训练接近混合精度性能、fused Triton 实现的计算路径、全解耦权重衰减，以及在后向传播中逐层执行优化步骤以释放梯度内存的 gradient release 与 optimizer accumulation。以 PyPI 包分发，提供在线文档。不支持编译、复数与 AMSGrad 等部分 PyTorch 特性。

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

- Kahan 求和实现纯 BFloat16 低精度训练（内存降低 37-45%）
- fused Triton 优化器默认启用，支持 NVIDIA/AMD/Intel GPU
- gradient release 在后向传播中逐层执行优化步骤
- 支持全解耦权重衰减

## 适用场景

- 在单 GPU 上以纯 BFloat16 训练模型以降低显存占用
- 在 PyTorch 训练脚本中替换标准优化器以调整权重衰减策略
- 显存受限场景下用 optimizer accumulation 替代梯度累积

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L10: optimi enables accurate low precision training via Kahan summation, integrates gradient release and optimizer accum
> L46: optimi implements the following optimizers:

## 星数曲线

```mermaid
xychart-beta
    title "warner-benjamin/optimi 星数(近 2 点)"
    x-axis ["2026-10-27", "2026-11-29"]
    y-axis "stars" 130 --> 132
    line [131, 131]
```

2026-10-27 131 → 2026-11-29 131（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `e5434b71eac5` · [字段定义](../../DATASET.md)*
