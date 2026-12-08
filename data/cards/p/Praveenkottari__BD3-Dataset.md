# Praveenkottari/BD3-Dataset

⭐ 40 · Jupyter Notebook · 推送 2026-10-25 · [GitHub](https://github.com/Praveenkottari/BD3-Dataset) · 组织维护

**给 CV 研究者提供建筑缺陷检测标注数据集**

BD3 是一个面向自动建筑巡检的公开图像数据集：包含 3,965 张标注 RGB 图像（6 类结构缺陷加正常墙面），另提供基于几何变换与颜色调整生成的 14,000 张增强图像。README 记录了数据采集流程（实拍 50 余栋建筑）与六类缺陷的样本分布，并用 ViT、VGG16、ResNet18、AlexNet、MobileNetV2 五个 torchvision 预训练模型给出基准评测结果。仓库附带预处理、增强、数据划分、训练评估与结果分析脚本；数据集通过 Kaggle 下载，无安装命令。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 3,965 张标注 RGB 图像，覆盖 6 类缺陷加正常墙面
- 14,000 张增强图像（旋转/翻转/亮度对比度调整）
- 五个 torchvision 预训练分类器的基准结果与混淆矩阵
- 附预处理、增强、划分、训练与结果分析 Python 脚本

## 适用场景

- 训练建筑结构缺陷识别模型
- 对比不同图像分类器在缺陷检测任务上的表现
- 研究数据增强对模型泛化能力的影响

## 场景标签

`目标检测` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: To address this gap, we present **BD3: Building Defects Detection Dataset**, specifically designed to evaluate and d
> L12: - **Original dataset**: 3,965 RGB images annotated to cover six common structural defects, along with normal wall i
> L52: To assess the utility and practical usefulness of the BD3 dataset, we benchmarked five deep learning-based image cl

## 星数曲线

```mermaid
xychart-beta
    title "Praveenkottari/BD3-Dataset 星数(近 3 点)"
    x-axis ["2026-11-08", "2026-11-13", "2026-12-08"]
    y-axis "stars" 38 --> 41
    line [39, 40, 40]
```

2026-11-08 39 → 2026-12-08 40（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `e97a9556c980` · [字段定义](../../DATASET.md)*
