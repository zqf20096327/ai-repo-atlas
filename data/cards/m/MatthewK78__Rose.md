# MatthewK78/Rose

⭐ 81 · Python · Apache-2.0 · 推送 2026-12-07 · [GitHub](https://github.com/MatthewK78/Rose) · 个人维护

**为 PyTorch 训练提供的无状态 range 归一化优化器库**

Rose 是一个 PyTorch 优化器实现，通过瞬时 per-slice range 归一化梯度更新进行优化，不维护动量或二阶矩等持久状态，显存占用与 SGD 相当。机制包括 zero-inclusive range 除数、仅向上稳定化、单元素 slice 的 signSGD 回退、slice 数量步长补偿、梯度中心化、解耦指数权重衰减与 BF16 随机舍入写回。要求 Python ≥3.10、PyTorch ≥2.0，通过 pip 安装，面向需要训练或微调模型的开发者。README 建议禁用梯度裁剪并单独调节学习率。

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

- 无状态更新：不维护动量/方差缓冲，内存需求与 SGD 相当
- per-slice range 归一化，归一化元素约束在 [-1,1]
- 支持 FP32/FP64/FP16/BF16 计算精度与 BF16 随机舍入写回
- 提供梯度中心化、slice 数量步长补偿与解耦权重衰减

## 适用场景

- 作为 PyTorch 训练循环中的替代优化器接入模型训练
- 在显存受限场景下避免 Adam 类优化器的状态缓冲开销
- 微调或训练模型时按 README 建议调参并禁用梯度裁剪

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5: PyTorch Optimizer
> L43: The answer is Rose's central mechanism: **instantaneous per-slice range equilibration**. Instead of maintaining his
> L63: > Requires Python ≥ 3.10 and PyTorch ≥ 2.0

## 星数曲线

```mermaid
xychart-beta
    title "MatthewK78/Rose 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-05", "2026-12-18", "2026-12-22"]
    y-axis "stars" 78 --> 82
    line [79, 80, 81, 81]
```

2026-11-23 79 → 2026-12-22 81（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `20354ce861a3` · [字段定义](../../DATASET.md)*
