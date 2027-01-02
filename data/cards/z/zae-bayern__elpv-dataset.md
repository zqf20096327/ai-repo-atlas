# zae-bayern/elpv-dataset

⭐ 321 · Python · 推送 2026-12-25 · [GitHub](https://github.com/zae-bayern/elpv-dataset) · 组织维护

**面向科研的光伏电池缺陷 EL 图像标注数据集**

该仓库提供从光伏组件高分辨率电致发光（EL）图像中提取的太阳能电池图像数据集，含 2,624 张 300x300 8-bit 灰度图，来自 44 个不同组件，覆盖功能正常与不同退化程度的缺陷电池。每张图标注缺陷概率（0-1 浮点值）与电池类型（单晶/多晶），并可返回所属组件 ID。图像已做尺寸、透视归一化与镜头畸变消除。以 Python 包形式通过 pip 安装，附带学术论文引用信息。图像采用 CC BY-NC-SA 4.0 许可，Python 代码采用 Apache 2.0 许可。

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

- 2,624 张 300x300 灰度 EL 电池图像，来自 44 个光伏组件
- 每张图带缺陷概率（0-1）与单晶/多晶类型标注
- 支持按组件 ID 筛选同源电池样本（load_dataset(return_module_ids=True)）
- 图像已归一化尺寸、透视并消除镜头畸变

## 适用场景

- 训练光伏电池缺陷检测/分类模型
- 作为基准数据集比较缺陷识别算法
- 研究中按组件来源分组分析电池退化情况

## 场景标签

`科研工具` `目标检测` · 领域:学习与行业

## 证据(README 行号)

> L6: This repository provides a dataset of solar cell images extracted from
> L14: The dataset contains 2,624 samples of 300x300 pixel 8-bit grayscale images of
> L26: Every image is annotated with a defect probability (a floating point value

## 星数曲线

```mermaid
xychart-beta
    title "zae-bayern/elpv-dataset 星数(近 6 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-07", "2026-12-15", "2026-12-17", "2027-01-02"]
    y-axis "stars" 316 --> 322
    line [317, 318, 319, 320, 321, 321]
```

2026-12-03 317 → 2027-01-02 321（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `a2eda85807f0` · [字段定义](../../DATASET.md)*
