# qbarthelemy/PyPermut

⭐ 28 · Python · 推送 2026-12-16 · [GitHub](https://github.com/qbarthelemy/PyPermut) · 个人维护

**给统计与机器学习用户的多变量置换检验 Python 库**

实现统计与机器学习场景的置换检验 Python 包：将参数与非参数检验扩展到多变量样本，通过随机置换采样零分布计算精确 p 值，并支持多变量情形下的族错误率校正（rmax/tmax/Fmax 等变体）与成对事后检验；另提供基于任意模型预测指标的通用置换检验（AUROC、AUPR、负对数似然等）。以标准 Python 模块形式从源码安装，示例见 examples 目录，文档标注为 TODO。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 Pearson/Spearman 相关、t 检验、Wilcoxon、Mann-Whitney、ANOVA、Kruskal-Wallis、Friedman 等检验的置换版本
- 多变量情形自然完成多重检验校正，修正族错误率
- 提供基于模型预测的任意指标的通用置换检验（如 AUROC/AUPR）
- 全部置换可评估时给出精确 p 值

## 适用场景

- 对多变量相关或位置差异做非参数显著性检验
- 对模型的预测指标（AUROC/AUPR 等）做置换显著性评估
- 多变量成对事后比较并校正族错误率

## 场景标签

 · 领域:统计/科学计算

## 证据(README 行号)

> L8: PyPermut is a Python package implementing permutation tests, for statistics and
> L20: Furthermore, this package offers several functions for machine learning, like a

## 星数曲线

```mermaid
xychart-beta
    title "qbarthelemy/PyPermut 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-18"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-16 28 → 2026-12-18 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `a47d36b83194` · [字段定义](../../DATASET.md)*
