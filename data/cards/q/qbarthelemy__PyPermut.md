# qbarthelemy/PyPermut

⭐ 28 · Python · 推送 2026-12-18 · [GitHub](https://github.com/qbarthelemy/PyPermut) · 个人维护

**为统计与机器学习提供置换检验的 Python 包**

PyPermut 是实现置换检验的 Python 包，服务于统计学与机器学习场景：将 SciPy 的参数与非参数检验扩展为多变量样本的置换检验，支持计算精确 p 值和多重检验校正（rmax/tmax 等十类置换检验），并针对相关变量校正 family-wise error rate。另提供基于模型预测（如 AUROC、AUPR）的通用置换检验函数。采用 3-clause BSD 许可，从源码 pip 安装，示例见 examples 目录，测试用 pytest。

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

- 将 SciPy 多类统计检验扩展为多变量置换检验
- 支持精确 p 值计算与多重检验校正
- 提供针对模型预测任意指标的通用置换检验
- 覆盖相关、位置、趋势检验及成对 post-hoc 检验

## 适用场景

- 对多变量样本做非参数假设检验并计算精确 p 值
- 校正多个相关变量的多重比较问题
- 评估机器学习模型预测指标（如 AUROC）的统计显著性

## 场景标签

 · 领域:统计/科学计算

## 证据(README 行号)

> L8: PyPermut is a Python package implementing permutation tests, for statistics and
> L20: Furthermore, this package offers several functions for machine learning, like a
> L21: generic permutation test for any metric based on the predictions of a model

## 星数曲线

```mermaid
xychart-beta
    title "qbarthelemy/PyPermut 星数(近 2 点)"
    x-axis ["2026-12-16", "2026-12-19"]
    y-axis "stars" 27 --> 29
    line [28, 28]
```

2026-12-16 28 → 2026-12-19 28（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `9ba969dc16b8` · [字段定义](../../DATASET.md)*
