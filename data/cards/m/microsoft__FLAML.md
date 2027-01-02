# microsoft/FLAML

⭐ 4,447 · Jupyter Notebook · MIT · 推送 2026-12-31 · [GitHub](https://github.com/microsoft/FLAML) · [官网](https://microsoft.github.io/FLAML/) · 组织维护

**面向开发者的轻量 AutoML 与超参调优 Python 库**

FLAML 是微软研究院等机构产出的一项研究成果转化而来的 Python 库，提供 AutoML 与自动调优能力：对分类、回归等任务在资源约束下自动完成模型选择与超参数优化；tune 模块支持对自定义函数、基础模型推理超参、MLOps/LMOps 流水线配置做大搜索空间调优；zero-shot AutoML 允许沿用 lightgbm/xgboost 等既有训练 API 并自动设定超参；3.0 版将 AutoFE 特征工程、可导出的 scikit-learn 流水线、MLflow 集成与可视化并入公共库。支持 Python 3.10–3.15，经 pip 安装，另存在 ML.NET 中的 .NET 实现。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- scikit-learn 风格的 AutoML estimator，三行代码即可启动
- tune.run 通用超参调优，支持异构评估成本与提前停止
- zero-shot AutoML：沿用 lightgbm/xgboost 原有训练 API
- AutoFE 特征工程、MLflow 集成与交互式可视化（3.0 起公开）

## 适用场景

- 在低算力预算下为分类/回归数据自动寻找高质量模型
- 为 XGBoost/LightGBM/随机森林等做快速超参调优
- 对自定义评估函数做通用配置搜索
- 在 MLOps/LMOps 工作流中做经济的自动调优

## 场景标签

`MLOps` · 领域:训练与推理

## 证据(README 行号)

> L19: FLAML is a lightweight Python library for efficient automation of machine
> L23: - FLAML enables economical automation and tuning for ML/AI workflows, including model selection and hyperparameter 
> L25: - It supports fast and economical automatic tuning (e.g., inference hyperparameters for foundation models, configur

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FLAML 星数(近 16 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-25", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 4424 --> 4449
    line [4426, 4428, 4431, 4433, 4434, 4435, 4437, 4439, 4440, 4443, 4445, 4446, 4445, 4446, 4447, 4447]
```

2026-12-03 4,426 → 2027-01-02 4,447（+21）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `aa55c0e61df1` · [字段定义](../../DATASET.md)*
