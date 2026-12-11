# maks-sh/scikit-uplift

⭐ 820 · Python · MIT · 推送 2026-12-09 · [GitHub](https://github.com/maks-sh/scikit-uplift) · [官网](https://www.uplift-modeling.com) · 组织维护

**面向数据科学家的 scikit-learn 风格 uplift 建模 Python 库**

scikit-uplift (sklift) 是用于 uplift 建模的 Python 包，围绕 scikit-learn API 提供模型实现（S-learner、类变换、双模型等方法）、评估指标（uplift@k、Qini/AUUC 曲线）和可视化工具。用于估计干预的因果效应，识别行为最可能因营销活动而改变的用户；支持构建 scikit-learn pipeline 与交叉验证比较模型，并附带九个 uplift 数据集。要求 Python 3.11+，从 PyPI 或源码安装。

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

- 提供 S-learner、类变换、transformed outcomes、双模型等多种 uplift 建模方法
- 提供 uplift@k、Qini、AUUC 等评估指标与曲线可视化
- 附带九个 uplift 数据集用于研究与基准测试
- 兼容 scikit-learn pipeline 与交叉验证流程

## 适用场景

- 识别营销活动中最可能被改变行为的客户群体
- 结合流失模型与 uplift 模型对易流失客户发放激励
- 单人触达成本高时将活动聚焦于小范围高增量人群

## 场景标签

 · 领域:机器学习/因果推断

## 证据(README 行号)

> L45: **scikit-uplift (sklift)** is a Python package for uplift modeling, with fast model implementations, evaluation met
> L47: Uplift modeling estimates the causal effect of a treatment, helping identify customers whose behavior is most likel

## 星数曲线

```mermaid
xychart-beta
    title "maks-sh/scikit-uplift 星数(近 3 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-11"]
    y-axis "stars" 819 --> 822
    line [821, 820, 820]
```

2026-12-05 821 → 2026-12-11 820（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `73f2583d8920` · [字段定义](../../DATASET.md)*
