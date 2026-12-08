# HappyFox001/CleanJepa

⭐ 442 · Python · MIT · 推送 2026-12-06 · [GitHub](https://github.com/HappyFox001/CleanJepa) · 个人维护

**面向 ML 研究者的纯 PyTorch JEPA 与潜在世界模型实现库**

以纯 PyTorch 实现 JEPA 与潜在世界模型系列（LeWM、LpWM、I-JEPA、V-JEPA、DINO-WM 等），每个训练配方对应单文件脚本，训练循环完整可见；模块化的编码器、预测器、正则器、规划器可独立复用并标注张量形状。在 Grid9 六个关卡基准上训练并评估规划成功率。库部分发布于 PyPI，仅依赖 torch；配方脚本通过 git clone 仓库并以 pip 可编辑安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 每个方法一个配方文件，训练循环完整可见
- 模块化组件（编码器/预测器/正则器/规划器）可独立复用
- 支持 SDPA flash attention、torch.compile、混合精度与 torchrun 多卡
- 在单张消费级 GPU（RTX 3060）上可在数分钟级完成一个关卡的训练

## 适用场景

- 复现或研究 JEPA / 潜在世界模型算法
- 在自己的环境中训练世界模型并评估规划能力
- 把编码器、正则器或规划器作为库组件单独调用

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L5:  Readable, hackable JEPAs and latent world models in plain PyTorch.
> L22: CleanJepa builds both:
> L19: A JEPA learns by predicting the representation of what it cannot see, instead of reconstructing

## 星数曲线

```mermaid
xychart-beta
    title "HappyFox001/CleanJepa 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-08"]
    y-axis "stars" 33 --> 479
    line [70, 162, 280, 393, 442, 442]
```

2026-12-03 70 → 2026-12-08 442（+372）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7c1a890d7001` · [字段定义](../../DATASET.md)*
