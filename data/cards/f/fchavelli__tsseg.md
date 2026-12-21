# fchavelli/tsseg

⭐ 25 · Python · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/fchavelli/tsseg) · [官网](https://fchavelli.github.io/tsseg) · 个人维护

**时间序列分割 Python 库：40+ 算法统一 API**

统一时间序列分割算法的 Python 工具包，覆盖变点检测（37 个检测器）与状态检测（10 个检测器）两类任务，全部以 scikit-learn 风格估计器实现，遵循 aeon 的 segmenter 接口（fit/predict/fit_predict）。提供 F1、Covering、ARI、SMS 等评估指标，支持无监督与给定段数的引导模式；核心依赖 NumPy/pandas/SciPy/scikit-learn/statsmodels，重型后端（PyTorch、TensorFlow、Prophet 等）通过 extras 按需安装。在 ECML-PKDD 2026 Demo Track 发表，提供浏览器端交互演示与 TSB-SEG 基准（592 条序列）。许可为 AGPL-3.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 40+ 检测器统一为 scikit-learn 风格 API，兼容 aeon segmenter 接口
- 变点与状态两类任务各有配套指标（F1/Covering/ARI/AMI/SMS）
- 无监督与引导模式可选，带 TSB-SEG 基准与交互式分类学页面
- 核心轻量，PyTorch/TensorFlow/Prophet 等按 extras 按需安装

## 适用场景

- 对人体活动、生理信号等多元序列做变点定位
- 给时间点打状态标签（睡眠阶段、行为状态等）
- 在公开数据上对比多种分割算法的效果
- 教学中交互式演示分割算法差异

## 场景标签

 · 领域:机器学习/时间序列分析

## 证据(README 行号)

> L5:  Change point detection and state detection: 40+ algorithms, one scikit-learn-style API
> L30: **tsseg** unifies algorithms for **time series segmentation**
> L43: - **One API for every method.** Each detector is a scikit-learn estimator that

## 星数曲线

```mermaid
xychart-beta
    title "fchavelli/tsseg 星数(近 8 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-19", "2026-12-21"]
    y-axis "stars" 17 --> 26
    line [18, 19, 20, 21, 23, 24, 25, 25]
```

2026-11-22 18 → 2026-12-21 25（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `3f4261a180ce` · [字段定义](../../DATASET.md)*
