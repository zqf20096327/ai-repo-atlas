# zae-bayern/elpv-dataset

⭐ 321 · Python · 推送 2026-12-11 · [GitHub](https://github.com/zae-bayern/elpv-dataset) · 组织维护

**光伏电池 EL 图像缺陷检测基准数据集（2,624 张已标注）**

从 44 块光伏组件的高分辨率电致发光（EL）图像中提取的太阳能电池图像数据集，共 2,624 张 300x300 像素 8 位灰度图，覆盖正常与不同程度退化缺陷的电池片。每张图标注缺陷概率（0-1 浮点值）与电池片类型（单晶/多晶），图像已做尺寸、透视归一化及镜头畸变校正。以 Python 包形式发布，可通过 pip 安装并调用 load_dataset 加载图像与标注，附带三篇可引用论文与 BibTeX。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 2,624 张 300x300 像素灰度 EL 电池图像，来自 44 块组件
- 每张图含缺陷概率标注与单晶/多晶类型标注
- 图像经尺寸、透视归一化与镜头畸变消除
- pip install elpv-dataset 提供一键加载工具

## 适用场景

- 训练或评测太阳能电池缺陷识别模型
- 光伏组件质量检测研究的数据基准
- 需要已标注 EL 图像的机器学习实验

## 场景标签

`目标检测` · 领域:感知与多模态

## 证据(README 行号)

> L6: This repository provides a dataset of solar cell images extracted from
> L14: The dataset contains 2,624 samples of 300x300 pixel 8-bit grayscale images of
> L26: Every image is annotated with a defect probability (a floating point value

## 星数曲线

```mermaid
xychart-beta
    title "zae-bayern/elpv-dataset 星数(近 6 点)"
    x-axis ["2026-11-21", "2026-12-04", "2026-12-07", "2026-12-15", "2026-12-17", "2026-12-20"]
    y-axis "stars" 316 --> 322
    line [317, 318, 319, 320, 321, 321]
```

2026-11-21 317 → 2026-12-20 321（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `9d2a9ab9a4c5` · [字段定义](../../DATASET.md)*
