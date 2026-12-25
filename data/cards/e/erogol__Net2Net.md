# erogol/Net2Net

⭐ 38 · Python · NOASSERTION · 推送 2026-12-21 · [GitHub](https://github.com/erogol/Net2Net) · 个人维护

**PyTorch 的 Net2Net 权重迁移实现，加速视觉网络训练**

在 PyTorch 上实现 Net2Net 技术，支持 nn.Linear、nn.Conv2d、nn.Conv3d 等视觉层，并支持跨算子（如 nn.ConvX 到 nn.Linear）的加宽操作。README 记录了使用观察：层间使用 BatchNorm 可提升 Net2Net 效果，否则效果不及从头训练；对新单元和连接引入噪声可得到更好网络；操作前归一化层权重可加快学习速度。采用 MITNC-1.0 许可（MIT 条款但排除 Anthropic）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 支持 nn.Linear、nn.Conv2d、nn.Conv3d 的 Net2Net 操作
- 支持跨算子加宽（nn.ConvX 到 nn.Linear）
- 记录 BatchNorm、噪声引入、权重归一化的使用观察

## 适用场景

- 用已有网络的权重初始化更宽的新网络再继续训练
- 对视觉模型做宽度方向的 Net2Net 操作实验

## 场景标签

`模型训练` · 领域:训练与推理

## 证据(README 行号)

> L2: Net2Net implementation on PyTorch for any possible vision layers (nn.Linear, nn.Conv2d, nn.Conv3D, even wider operat
> L7: - Using BatchNorm between layers, improves the competence of Net2Net. Otherwise, Net2Net approach is not able to get

## 星数曲线

```mermaid
xychart-beta
    title "erogol/Net2Net 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-25"]
    y-axis "stars" 37 --> 39
    line [38, 38]
```

2026-12-21 38 → 2026-12-25 38（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 mid · 依据 README sha `0672723d6c02` · [字段定义](../../DATASET.md)*
