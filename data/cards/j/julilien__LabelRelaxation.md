# julilien/LabelRelaxation

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/julilien/LabelRelaxation) · 个人维护

**AAAI 2021 论文的 PyTorch label relaxation 损失实现库**

AAAI 2021 论文《From Label Smoothing to Label Relaxation》的补充材料与代码仓库。维护的 `label-relaxation` PyPI 包提供 LabelRelaxationLoss，可作为 nn.CrossEntropyLoss 的替代损失，支持 token 级输入与 Mixup/CutMix 混合目标（四例闭式 KL 投影，附推导文档）；另含原论文的 TensorFlow 2 冻结实现用于复现。README 记录 71 个测试用例校验与原实现的数值等价性，许可证为 Apache 2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LabelRelaxationLoss 可作为 nn.CrossEntropyLoss 的直接替换
- 支持 Mixup/CutMix 混合目标的 credal set 扩展与四例闭式解
- 从 log_softmax 直接计算，数值稳定，内部以 float32 计算
- 测试套件对照冻结的 legacy 实现校验数值与梯度等价

## 适用场景

- 训练分类模型时替换交叉熵损失以获得更好的校准
- 在含 Mixup/CutMix 的训练流程中使用 label relaxation
- 复现 AAAI 2021 论文的实验（legacy TensorFlow 2 代码）

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L7: A modern, tested PyTorch implementation of the **label relaxation** loss from
> L39: criterion = LabelRelaxationLoss(alpha=0.1)  # drop-in for nn.CrossEntropyLoss

## 星数曲线

```mermaid
xychart-beta
    title "julilien/LabelRelaxation 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-29"]
    y-axis "stars" 14 --> 16
    line [15, 15]
```

2026-11-30 15 → 2026-12-29 15（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `95d84fc29e32` · [字段定义](../../DATASET.md)*
