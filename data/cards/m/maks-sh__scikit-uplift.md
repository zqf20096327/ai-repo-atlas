# maks-sh/scikit-uplift

⭐ 823 · Python · MIT · 推送 2026-12-24 · [GitHub](https://github.com/maks-sh/scikit-uplift) · [官网](https://www.uplift-modeling.com) · 组织维护 · 中文 README

**面向营销场景的 Python uplift 建模库**

scikit-uplift (sklift) 是一个用于 uplift 建模的 Python 包，提供多种模型实现（S-learner、类变换、双模型等方法）、评估指标与可视化工具，接口遵循 scikit-learn API 风格。核心用途是估计处理（如营销活动）的因果效应，识别行为最可能被改变的客户。支持构建 scikit-learn pipeline 与交叉验证比较模型，附带九个 uplift 数据集用于实验与基准测试。要求 Python 3.11+，可从 PyPI 或源码安装。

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

- 支持 S-learner、类变换、transformed outcomes、双模型等多种 uplift 建模方法
- 提供 uplift@k、Qini 曲线、uplift AUC 等评估指标与可视化
- 附带九个 uplift 数据集供实验与基准测试
- 兼容 scikit-learn 估计器并可构建 pipeline 与交叉验证

## 适用场景

- 识别营销活动中行为最可能因干预而改变的客户
- 将流失模型与 uplift 模型结合，对易流失客户发放奖励
- 单个客户触达成本高时聚焦少量高价值目标人群

## 场景标签

 · 领域:机器学习/因果推断与营销分析

## 证据(README 行号)

> L33: **scikit-uplift (sklift)** is a Python package for uplift modeling, with fast model implementations, evaluation met
> L35: Uplift modeling estimates the causal effect of a treatment, helping identify customers whose behavior is most likel

## 星数曲线

```mermaid
xychart-beta
    title "maks-sh/scikit-uplift 星数(近 5 点)"
    x-axis ["2026-12-05", "2026-12-10", "2026-12-14", "2026-12-18", "2026-12-24"]
    y-axis "stars" 819 --> 824
    line [821, 820, 821, 823, 823]
```

2026-12-05 821 → 2026-12-24 823（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `a15b65144260` · [字段定义](../../DATASET.md)*
