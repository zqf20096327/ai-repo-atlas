# microsoft/FLAML

⭐ 4,440 · Jupyter Notebook · MIT · 推送 2026-12-19 · [GitHub](https://github.com/microsoft/FLAML) · [官网](https://microsoft.github.io/FLAML/) · 组织维护

**给 ML/AI 开发者的低成本 AutoML 与超参调优库**

FLAML 是微软研究院等机构研究成果衍生的轻量 Python 库，面向机器学习与 AI 工作流的自动化与调优：在资源约束下自动完成模型选择与超参数优化，支持分类/回归等常见任务的快速建模，也可作为 XGBoost、LightGBM 等学习器的调参工具或自定义函数的通用调优器，并提供零样本 AutoML（按训练数据自动设定超参）。3.0 版加入 AutoFE 特征工程、可导出的 scikit-learn pipeline、MLflow 集成与可视化；Python 3.10–3.14 支持，另存在 ML.NET 的 .NET 实现。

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

- scikit-learn 风格的三行代码 AutoML 入口（AutoML.fit）
- 通用超参调优工具 tune.run，支持异构评估成本与提前停止
- 零样本 AutoML：沿用 lightgbm/xgboost 训练 API 自动配置超参
- 3.0 提供 AutoFE 特征工程、pipeline 导出与 MLflow 集成

## 适用场景

- 在低算力预算下快速得到分类/回归模型
- 为 XGBoost/LightGBM 等做快速超参数搜索
- 对自定义函数做带时间预算的通用调优
- 为基座模型推理超参做经济的自动调优

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L17: FLAML is a lightweight Python library for efficient automation of machine
> L21: - FLAML enables economical automation and tuning for ML/AI workflows, including model selection and hyperparameter 
> L22: - For common machine learning tasks like classification and regression, it quickly finds quality models for user-pr

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FLAML 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-20"]
    y-axis "stars" 4420 --> 4441
    line [4422, 4421, 4422, 4425, 4423, 4426, 4428, 4431, 4433, 4434, 4435, 4437, 4439, 4440, 4440]
```

2026-11-21 4,422 → 2026-12-20 4,440（+18）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `e8a0232dcaf2` · [字段定义](../../DATASET.md)*
