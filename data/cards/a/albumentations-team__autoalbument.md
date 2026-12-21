# albumentations-team/autoalbument

⭐ 205 · Python · MIT · 推送 2026-12-07 · [GitHub](https://github.com/albumentations-team/autoalbument) · [官网](https://albumentations.ai/docs/autoalbument/) · 组织维护

**为图像分类/分割任务自动搜索增强策略的 AutoML 工具**

AutoAlbument 是基于 Faster AutoAugment 算法的 AutoML 工具，从数据中学习图像增强策略，免去手动选择增强方法与调参。使用流程：编写配置文件与自定义 PyTorch Dataset，工具通过 GAN 搜索增强策略并生成策略文件，随后可在 Albumentations 流水线中加载使用。支持图像分类与语义分割任务，README 附带 CIFAR10/SVHN/ImageNet/Pascal VOC/Cityscapes 上的基准对比表，并需 Python 3.6 以上环境。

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

- 基于 Faster AutoAugment 算法从数据中学习增强策略
- 使用 GAN 搜索策略并输出可直接加载的策略文件
- 支持图像分类与语义分割两类任务
- 提供多个数据集的示例配置与 autoalbument-search 命令行入口

## 适用场景

- 为分类模型自动搜索数据增强策略
- 为语义分割模型寻找增强配置
- 在 Albumentations 流水线中加载搜索到的策略

## 场景标签

 · 领域:机器学习/AutoML

## 证据(README 行号)

> L3: AutoAlbument is an AutoML tool that learns image augmentation policies from data using the Faster AutoAugment algori
> L5: The library supports image classification and semantic segmentation tasks. You can use Albumentations to utilize pol

## 星数曲线

```mermaid
xychart-beta
    title "albumentations-team/autoalbument 星数(近 3 点)"
    x-axis ["2026-12-09", "2026-12-13", "2026-12-21"]
    y-axis "stars" 204 --> 207
    line [206, 205, 205]
```

2026-12-09 206 → 2026-12-21 205（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `83efa2694d50` · [字段定义](../../DATASET.md)*
