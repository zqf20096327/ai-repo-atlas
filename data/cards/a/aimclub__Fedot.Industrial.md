# aimclub/Fedot.Industrial

⭐ 88 · Python · BSD-3-Clause · 推送 2026-12-09 · [GitHub](https://github.com/aimclub/Fedot.Industrial) · [官网](https://github.com/aimclub/Fedot.Industrial/wiki) · 组织维护 · 中文 README

**面向工业时序任务的 AutoML 框架：分类/回归/预测/异常检测**

基于 FEDOT AutoML 框架构建的 Python 库，针对工业问题时序预测、分类与回归提供自动化建模。核心机制为 FedotIndustrial 类的 fit/predict 接口：fit 执行特征抽取与管道优化并返回组合管道，predict 输出目标值，get_metrics 计算质量指标；支持异常检测任务，输入接受 NumPy 数组或 Pandas DataFrame。README 提供在 UCR 等 112 个数据集上的基准结果、多变量分类与回归对比表及建筑能耗真实案例 notebook。要求 Python 3.10 或 3.11，3.12 尚不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | BSD-3-Clause |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- fit/predict 高层 API：自动特征抽取、管道优化与指标评估
- 覆盖分类、回归、时序预测与异常检测四类任务
- neural core 可脱离 FEDOT 独立安装，基础预测包不依赖 PyTorch
- 附带 UCR 112 数据集基准与建筑能耗案例 notebook

## 适用场景

- 工业传感器时序数据的自动分类与异常检测
- 建筑能耗等时序预测建模
- 时序回归任务（如能耗、空气质量预测）

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L73: Fedot.Ind is a automated machine learning framework designed to solve industrial problems related
> L116: Fedot.Ind provides a high-level API that allows you to use its capabilities in a simple way.
> L131: - ``FedotIndustrial.fit()`` begins the feature extraction, optimization and returns the resulting composite pipeli

## 星数曲线

```mermaid
xychart-beta
    title "aimclub/Fedot.Industrial 星数(近 2 点)"
    x-axis ["2026-11-13", "2026-12-12"]
    y-axis "stars" 87 --> 89
    line [88, 88]
```

2026-11-13 88 → 2026-12-12 88（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-28 · 置信度 high · 依据 README sha `e1242db00368` · [字段定义](../../DATASET.md)*
