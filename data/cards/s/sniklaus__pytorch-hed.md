# sniklaus/pytorch-hed

⭐ 524 · Python · GPL-3.0 · 推送 2026-11-29 · [GitHub](https://github.com/sniklaus/pytorch-hed) · 个人维护

**研究者的 HED 边缘检测 PyTorch 复现实现**

对 Holistically-Nested Edge Detection（HED）的个人 PyTorch 复现，对输入图像运行模型生成边缘检测结果（run.py --model bsds500）。README 说明实现使用官方权重但与原 Caffe 版本不完全一致，在 BSDS500 数据集上 ODS=0.774（官方为 0.780），并附引用条目与许可遵循提示。面向需要用 PyTorch 运行 HED 边缘检测的使用者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 用 run.py 对自有图像运行 HED 边缘检测，提供 bsds500 模型
- 使用官方预训练权重，BSDS500 上 ODS=0.774
- 附论文与实现的引用条目（BibTeX）

## 适用场景

- 对自有图像运行 HED 生成边缘检测结果
- 在 PyTorch 环境中复现 HED 论文结果

## 场景标签

 · 领域:计算机视觉/边缘检测

## 证据(README 行号)

> L2: This is a personal reimplementation of Holistically-Nested Edge Detection [1] using PyTorch. Should you be making us
> L14: python run.py --model bsds500 --in ./images/sample.png --out ./out.png

## 星数曲线

```mermaid
xychart-beta
    title "sniklaus/pytorch-hed 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 523 --> 525
    line [524, 524]
```

2026-11-30 524 → 2026-12-02 524（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `42ff78a93f15` · [字段定义](../../DATASET.md)*
