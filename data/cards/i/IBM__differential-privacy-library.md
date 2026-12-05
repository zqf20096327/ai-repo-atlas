# IBM/differential-privacy-library

⭐ 922 · Python · MIT · 推送 2026-12-04 · [GitHub](https://github.com/IBM/differential-privacy-library) · [官网](https://diffprivlib.readthedocs.io) · 组织维护

**IBM 出品的差分隐私通用 Python 库，用于实验与原型**

面向差分隐私（DP）的通用 Python 库，提供 sklearn 风格的差分隐私机器学习模型（如 GaussianNB），通过 epsilon 参数控制隐私预算；可用于 DP 实验、评估 DP 对机器学习与数据分析的影响、原型化自有 DP 算法。2019 年首发，附带示例 notebooks 与 pytest 单元测试。README 声明公开版本仅面向研究与教育用途，生产环境需联系作者。支持 pip 或源码安装，需要 Python 3。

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

- 提供 sklearn 风格 API 的差分隐私分类器（如 models.GaussianNB）
- 通过 epsilon 参数控制隐私水平，支持边界参数 bounds
- 附带 notebooks 示例目录与 pytest 单元测试
- 基于多篇 DP 机制研究论文实现（Bounded Laplace、安全随机采样等）

## 适用场景

- 在训练数据上实验差分隐私机器学习模型
- 评估不同 epsilon 值对模型精度的影响
- 原型化自己的差分隐私算法
- 学习和教学差分隐私概念

## 场景标签

 · 领域:数据隐私/机器学习

## 证据(README 行号)

> L12: Diffprivlib is a general-purpose library for differential privacy (DP). Use diffprivlib if you are looking to:
> L33: Now, let's train a differentially private naive Bayes classifier. Our classifier __runs just like an `sklearn` clas

## 星数曲线

```mermaid
xychart-beta
    title "IBM/differential-privacy-library 星数(近 8 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-20", "2026-11-26", "2026-12-04", "2026-12-05"]
    y-axis "stars" 918 --> 923
    line [920, 919, 920, 921, 920, 921, 922, 922]
```

2026-11-02 920 → 2026-12-05 922（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e65899418f38` · [字段定义](../../DATASET.md)*
