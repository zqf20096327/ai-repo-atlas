# italo-goncalves/geoML

⭐ 119 · Python · GPL-3.0 · 推送 2026-12-24 · [GitHub](https://github.com/italo-goncalves/geoML) · 个人维护

**面向地质/空间数据的变分高斯过程建模 Python 库**

geoML 是基于变分高斯过程的空间与地球科学数据建模 Python 包：单一模型可混合连续、类别与成分变量，通过训练的 warping 处理非高斯数据，支持块体支撑与全程条件模拟。面向矿业与地球科学场景，提供钻孔解译、混合长度区间训练、自适应块体模型预测、品位壳网格提取与空间折交叉验证，支持 Zarr/PyVista/DXF 等格式交换，后端为 TensorFlow，可在 CPU 或 GPU 运行。附十七章手册、API 文档及 Claude Code 插件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `dual` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 变分高斯过程统一建模连续、类别与成分变量
- 钻孔数据处理到块体模型预测的矿业工作流
- 每次预测附带条件模拟与空间连续实现
- 随仓库发布 Claude Code 插件承载包的使用知识

## 适用场景

- 矿山钻孔数据建模与品位插值
- 隐式地质建模与岩体/品位壳提取
- 空间数据的条件模拟与不确定性评估
- 太阳黑子周期等非平稳时间序列预测

## 场景标签

 · 领域:地球科学/空间统计

## 证据(README 行号)

> L9: geoML is a Python package of machine learning models for spatial and
> L10: geoscientific data, built on **variational Gaussian processes**. Kriging's
> L24: The grid now holds the prediction, its uncertainty, fifty realizations and

## 星数曲线

```mermaid
xychart-beta
    title "italo-goncalves/geoML 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-07", "2026-12-25", "2026-12-26"]
    y-axis "stars" 116 --> 120
    line [117, 118, 119, 119]
```

2026-11-27 117 → 2026-12-26 119（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `8dfb3d71159b` · [字段定义](../../DATASET.md)*
