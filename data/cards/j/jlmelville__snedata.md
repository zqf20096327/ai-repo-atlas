# jlmelville/snedata

⭐ 13 · R · NOASSERTION · 推送 2026-12-28 · [GitHub](https://github.com/jlmelville/snedata) · [官网](http://jlmelville.github.io/snedata/) · 个人维护

**为 t-SNE 等降维方法生成仿真与常用示例数据的 R 包**

面向 R 用户的降维实验数据工具包：提供六个仿真数据集（网格、螺旋线、S 曲线、三叶结等）的生成函数，并收录/辅助获取 Distill 'How to use t-SNE Effectively' 数据、MNIST 类数据、CIFAR-10、Small NORB、Frey/Olivetti 人脸、20 Newsgroups、COIL、猛犸点云及历史 Isomap 数据集。安装依赖 pak，从 GitHub 发布标签安装；部分示例需 R.matlab 与 png 附加包。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 六个仿真数据集的本地生成函数
- 收录 MNIST、CIFAR-10、Small NORB、20 Newsgroups、COIL、猛犸点云等降维常用数据
- 含 How to use t-SNE Effectively 文章数据集与历史 Isomap 数据集
- 提供 pkgdown 站点数据集文章与长示例

## 适用场景

- 为 t-SNE 或其他降维算法准备可控结构的测试数据
- 复现降维论文中的经典示例数据集
- 教学中演示嵌入方法在不同形态数据上的表现

## 场景标签

 · 领域:机器学习/数据集

## 证据(README 行号)

> L8: This package provides functions for generating simple simulation datasets for use in Stochastic
> L20: The package includes simulation datasets, the datasets from
> L24: dimensionality reduction papers.

## 星数曲线

```mermaid
xychart-beta
    title "jlmelville/snedata 星数(近 2 点)"
    x-axis ["2026-12-01", "2026-12-31"]
    y-axis "stars" 12 --> 14
    line [13, 13]
```

2026-12-01 13 → 2026-12-31 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 high · 依据 README sha `7d31ac2a5111` · [字段定义](../../DATASET.md)*
