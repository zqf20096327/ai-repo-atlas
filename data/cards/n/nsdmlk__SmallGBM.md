# nsdmlk/SmallGBM

⭐ 16 · Python · MIT · 推送 2026-12-08 · [GitHub](https://github.com/nsdmlk/SmallGBM) · [官网](https://nsdmlk.github.io/SmallGBM/) · 个人维护

**面向小样本表格数据（n<1000）的梯度提升库**

针对 n<1000 小样本表格数据的梯度提升分类库，核心机制为鲁棒叶权重估计（中位数+自适应收缩）与随机分裂选择（每特征 5 个随机阈值），决策树以 C 实现（直方图 256 分位分箱），经 ctypes 从 Python 调用，安装时自动编译。仅提供 scikit-learn 兼容接口的分类器，回归未经验证且不推荐；在 n>1000 数据上精度与速度均落后于 XGBoost/LightGBM，作者明确限定适用范围。含不确定度估计接口与 arXiv 论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- C 核心（直方图分裂搜索，256 分位分箱），安装时自动编译
- 鲁棒叶权重：小叶用中位数，大叶用逆距离加权均值
- scikit-learn 兼容接口与 predict_with_uncertainty() 不确定度估计
- 无超参调节设计，统一默认参数

## 适用场景

- 在小样本表格数据上做分类建模且不想调超参
- 数据含离群点或标签噪声时的鲁棒训练
- 复现论文中零调参条件下的基准实验

## 场景标签

 · 领域:机器学习/表格数据建模

## 证据(README 行号)

> L16: SmallGBM is a gradient boosting library designed for **small datasets** (n < 1000). It combines robust leaf weight 
> L85: This library is the reference implementation of **SmallGBM** evaluated in the paper *"Small Data Machine Learning: 

## 星数曲线

```mermaid
xychart-beta
    title "nsdmlk/SmallGBM 星数(近 2 点)"
    x-axis ["2026-12-02", "2027-01-01"]
    y-axis "stars" 15 --> 17
    line [16, 16]
```

2026-12-02 16 → 2027-01-01 16（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `a7ce391a67e8` · [字段定义](../../DATASET.md)*
