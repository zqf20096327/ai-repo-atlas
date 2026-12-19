# fabsig/GPBoost

⭐ 709 · C++ · NOASSERTION · 推送 2026-12-16 · [GitHub](https://github.com/fabsig/GPBoost) · 个人维护

**树提升与高斯过程/混合效应模型组合的机器学习库**

GPBoost 是一个实现树提升、高斯过程与混合效应模型（潜在高斯模型）的软件库，可将树提升与高斯过程及随机效应模型结合（GPBoost 算法），也可独立使用高斯过程、线性/广义线性混合效应模型和树提升。主体以 C++ 编写，提供 C 接口及 Python、R 包，另有 CLI 版本与 CUDA 版本。方法论依据 Sigrist 的 JMLR/TPAMI 论文，适合统计建模与数据科学场景。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- GPBoost 算法将树提升与高斯过程/分组随机效应模型结合
- 支持多种似然（GPBoost 与 LaGaBoost）及高斯过程协方差函数、可扩展 GP 近似
- 以 C++ 编写，提供 C 接口、Python 包、R 包与 CLI 版本
- 联合学习协方差超参数与预测函数 F()

## 适用场景

- 对表格数据做非线性建模并获得不确定性量化的概率预测
- 对空间或时空数据进行连续/平滑的空间预测
- 建模高基数类别变量（分组随机效应）
- 独立使用高斯过程或（广义）线性混合效应模型

## 场景标签

 · 领域:机器学习/统计建模

## 证据(README 行号)

> L11: **GPBoost is a software library for tree-boosting, Gaussian processes, and mixed-effects models (aka latent Gaussia
> L28: The GPBoost algorithm combines tree-boosting with latent Gaussian models such as Gaussian process (GP) and grouped 

## 星数曲线

```mermaid
xychart-beta
    title "fabsig/GPBoost 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-28", "2026-12-05", "2026-12-19"]
    y-axis "stars" 705 --> 710
    line [708, 706, 707, 709, 709]
```

2026-11-20 708 → 2026-12-19 709（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `27df7b476ff0` · [字段定义](../../DATASET.md)*
