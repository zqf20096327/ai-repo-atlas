# menpo/menpo

⭐ 328 · Python · BSD-3-Clause · 推送 2026-11-29 · [GitHub](https://github.com/menpo/menpo) · [官网](http://www.menpo.org) · 组织维护

**面向 ML/CV 研究者的标注图像与网格数据处理工具库**

Menpo 是 Menpo Project 的核心 Python 包，用于导入、操作与可视化图像和网格数据，聚焦机器学习与计算机视觉中常见的标注数据；所有核心类型均为 Landmarkable，地标是一等公民，使图像掩膜、裁剪与对齐等任务操作直接。库本身依赖较复杂的第三方库，官方推荐 conda 安装（无需编译），也支持 pip。Python 3.10+；部分功能（3D 查看、DSIFT 特征、部分 warping 测试）依赖可选包 menpo3d、cyvlfeat、opencv。配套 Notebook 教程另库提供。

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

- 标注数据为核心设计：所有核心类型 Landmarkable，地标可视化与对齐操作简单
- 支持图像与网格（mesh）数据的导入、操作与可视化
- 提供 pip 与 conda-forge 两种安装途径
- 配套 Jupyter Notebook 教程库 menpo-notebooks

## 适用场景

- 处理带地标标注的图像数据集（掩膜、裁剪、对齐）
- 作为核心库实现机器学习与计算机视觉算法
- 通过 Notebook 交互式学习图像与网格数据处理

## 场景标签

`图像视频处理` · 领域:感知与多模态

## 证据(README 行号)

> L13: we focus on **annotated** data which is common within the fields of Machine
> L72: Menpo is designed to be a core library for implementing algorithms within

## 星数曲线

```mermaid
xychart-beta
    title "menpo/menpo 星数(近 3 点)"
    x-axis ["2026-11-18", "2026-11-20", "2026-12-01"]
    y-axis "stars" 327 --> 330
    line [329, 328, 328]
```

2026-11-18 329 → 2026-12-01 328（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `21945b9b1c82` · [字段定义](../../DATASET.md)*
