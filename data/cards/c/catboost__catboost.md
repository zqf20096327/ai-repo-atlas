# catboost/catboost

⭐ 9,243 · C++ · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/catboost/catboost) · [官网](https://catboost.ai) · 组织维护

**梯度提升决策树机器学习库，用于分类/回归/排序**

CatBoost 是基于决策树梯度提升的机器学习库，提供 Python、R、Java、C++ 接口及命令行版本，可从数值与类别特征训练模型并输出预测。支持 CPU 与 GPU/多 GPU 训练、通过 Apache Spark 与 CLI 的分布式训练，内置可视化工具、交叉验证、参数调优与特征重要度计算，并提供生产环境模型评估 API。README 中与同类 GBDT 库的质量与速度对比为项目自述声明。由 Yandex 以 Apache 2.0 许可维护，附两篇论文引用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Python/R/Java/C++/CLI 多语言接口，数值与类别特征均支持
- GPU 与多 GPU 训练，及基于 Apache Spark 的分布式训练
- 内置可视化、交叉验证、特征重要度与多种预测模式
- 提供生产环境模型评估 API 与 Apache Spark 包

## 适用场景

- 训练分类、回归与排序模型并部署预测
- 处理含类别特征的表格数据的机器学习任务
- 在 GPU 或 Spark 集群上做分布式训练

## 场景标签

 · 领域:机器学习库

## 证据(README 行号)

> L14: CatBoost is a machine learning method based on gradient boosting over decision trees.
> L20:  - Fast GPU and multi-GPU support for out-of-the box training.

## 星数曲线

```mermaid
xychart-beta
    title "catboost/catboost 星数(近 21 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-14"]
    y-axis "stars" 9202 --> 9244
    line [9205, 9206, 9207, 9209, 9211, 9210, 9211, 9213, 9218, 9221, 9223, 9226, 9229, 9231, 9233, 9232, 9233, 9234, 9235, 9238, 9241]
```

2026-11-15 9,205 → 2026-12-14 9,241（+36）


---
*卡片 v1 · prompt 1.4 · 生成 2026-10-20 · 置信度 high · 依据 README sha `b19a23f8d0dc` · [字段定义](../../DATASET.md)*
