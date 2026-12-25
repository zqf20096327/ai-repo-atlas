# DotWang/FullyContNet

⭐ 13 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/DotWang/FullyContNet) · 组织维护 · 中文 README

**高光谱图像分类论文 FullyContNet 的官方 PyTorch 实现**

TGRS 2021 论文 Fully Contextual Network 的官方实现，面向图像级高光谱场景分类，基于 PyTorch 构建，含 FCM（Fully Contextual Module）结构。通过 trainval.py 完成训练、评估与预测，输出精度、模型与分类图；支持 fine-tune（指定 resume 路径）与 APEX 混合精度训练（Salinas 数据集需关闭）。作者提供整图训练与滑窗部分图训练两种方式，并给出 Indian Pines 等数据集的运行示例。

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

- PyTorch 实现，trainval.py 一体化完成训练/评估/预测
- 支持 fine-tune 与 APEX 混合精度训练（含 Salinas 例外说明）
- 提供整图与滑窗两种训练方式以适配不同显存

## 适用场景

- 复现 TGRS 2021 FullyContNet 的高光谱分类结果
- 在 Indian Pines、Salinas、Houston 等数据集上训练分类模型
- 参考 FCM 结构开展高光谱场景解析研究

## 场景标签

`目标检测` `科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: ### Pytorch implementation of our paper for image-level hyperspectral image classification.
> L28: ## Usage
> L44: Then the evalution accuracies, the trained models and the classification map are separately saved.

## 星数曲线

```mermaid
xychart-beta
    title "DotWang/FullyContNet 星数(近 2 点)"
    x-axis ["2026-12-23", "2026-12-25"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-23 13 → 2026-12-25 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `9e31a7ebfc30` · [字段定义](../../DATASET.md)*
