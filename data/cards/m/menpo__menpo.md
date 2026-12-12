# menpo/menpo

⭐ 328 · Python · BSD-3-Clause · 推送 2026-12-10 · [GitHub](https://github.com/menpo/menpo) · [官网](http://menpo.github.io) · 组织维护

**面向 ML/CV 研究者的标注图像与网格数据处理工具库**

Menpo 是 Menpo Project 的核心 Python 包，用于导入、操作与可视化图像和网格数据，重点服务机器学习与计算机视觉领域常见的标注数据：所有核心类型均为 Landmarkable，地标是一等公民，可据此实现图像遮罩、裁剪与对齐。要求 Python 3.11+，推荐 conda 安装以避免编译，pip 亦可；3D 查看依赖 menpo3d，dsift 特征依赖 cyvlfeat。同项目另有 menpofit、menpo3d、menpodetect 等基于此核心的专门库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 图像与网格数据的导入、操作、可视化一体化
- 所有核心类型 Landmarkable，地标为一等公民，支持遮罩/裁剪/对齐
- conda 与 pip 两种安装途径，conda 免编译
- 配套 menpo-notebooks 提供 Jupyter 教程

## 适用场景

- 为 CV/ML 研究整理带地标标注的图像数据集
- 对图像做基于地标的裁剪、遮罩与对齐
- 通过 Jupyter notebook 交互式学习库功能

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: we focus on **annotated** data which is common within the fields of Machine
> L14: Learning and Computer Vision. All core types are `Landmarkable` and

## 星数曲线

```mermaid
xychart-beta
    title "menpo/menpo 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-12"]
    y-axis "stars" 327 --> 330
    line [329, 328, 328]
```

2026-11-18 329 → 2026-12-12 328（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `773cb6ae4f11` · [字段定义](../../DATASET.md)*
