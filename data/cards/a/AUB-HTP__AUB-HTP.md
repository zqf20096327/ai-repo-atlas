# AUB-HTP/AUB-HTP

⭐ 10 · Python · GPL-3.0 · 推送 2026-12-07 · [GitHub](https://github.com/AUB-HTP/AUB-HTP) · [官网](https://aub-htp.github.io/AUB-HTP/) · 组织维护

**分析 Alpha 稳定（重尾）分布的 Python 工具包**

贝鲁特美国大学出品的 Python 工具包，用于分析 Alpha 稳定（Levy-Stable）分布：提供单变量 PDF 计算、随机数生成、多元稳定分布采样（含各向同性/椭圆/离散/混合等谱测度采样器及自定义扩展基类），以及三个与 scikit-learn 兼容的机器学习组件——线性回归、KMeans 聚类和 PCA，面向含 alpha 稳定噪声/离群点的数据。通过 pip 安装，支持 S0/S1 参数化切换，附 arXiv 论文与参考文献列表。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单变量 PDF 与随机数生成，支持 S0/S1 参数化切换
- 多元稳定分布采样器标准库与自定义谱测度扩展基类
- 三个 scikit-learn 兼容组件：回归器、KMeans、PCA
- SciPy 兼容接口设计

## 适用场景

- 对含重尾噪声的金融数据做稳健线性回归
- 对含离群点的数据做聚类与降维
- 生成单变量/多元 alpha 稳定分布样本

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L9: American University of Beirut's Heavy Tails Package (AUB-HTP) is a modern python toolkit for analyzing Alpha Stable 
> L16: - **Scikit-learn compatible** `AlphaStableLinearRegressor` Linear regressor for Alpha Stable distributed data
> L131: `AlphaStableLinearRegressor` is built for data with alpha stable noise, where ordinary least squares would get thr

## 星数曲线

```mermaid
xychart-beta
    title "AUB-HTP/AUB-HTP 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-10"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-11-30 10 → 2026-12-10 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `44b4102dc435` · [字段定义](../../DATASET.md)*
