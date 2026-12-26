# NYU-DiffusionMRI/SMI

⭐ 30 · MATLAB · 推送 2026-12-02 · [GitHub](https://github.com/NYU-DiffusionMRI/SMI) · 组织维护

**白质扩散标准模型参数估计的 MATLAB 工具箱**

MATLAB 工具箱，对白质中水扩散的标准模型（SM）做参数估计：读取 4D 扩散加权数据与 FSL 格式的 bval/bvec 协议文件，可选支持多 B-tensor 形状与多 TE 输入，输出区隔分数、扩散系数、各向异性不变量及 T2 图。参数估计采用数据驱动的机器学习回归（默认三次多项式），配合随工具箱保存的 Gaussian 训练先验，也支持自定义均匀采样边界。不适用于灰质。README 声明此 MATLAB 版本将于 2026 年 12 月 31 日后停止维护，转向 DESIGNER-v2 中的 Python 实现（TMI）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于机器学习回归的 SM 参数估计（默认三次多项式）
- 支持 LTE 及多 B-tensor 形状、多回波时间（TE）输入
- 随工具箱附带保存的 Gaussian 训练先验，支持自定义先验
- 提供 example.m 与三个经 DESIGNER 预处理的示例数据集

## 适用场景

- 对临床 dMRI 数据估计白质微结构参数
- 利用多 TE 数据生成区隔 T2 图
- 复现 NeuroImage 2022 论文中的 SM 可重复性实验

## 场景标签

 · 领域:科研/医学影像分析

## 证据(README 行号)

> L6: This MATLAB toolbox contains all necessary functions for parameter estimation of the Standard Model (SM) of diffusio
> L113: Then, the SM parameters are estimated from the rotational invariants of the signal (up to L=4 as default option). 

## 星数曲线

```mermaid
xychart-beta
    title "NYU-DiffusionMRI/SMI 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-27 30 → 2026-12-26 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `ee9a430e3304` · [字段定义](../../DATASET.md)*
