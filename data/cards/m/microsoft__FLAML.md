# microsoft/FLAML

⭐ 4,426 · Jupyter Notebook · MIT · 推送 2026-12-03 · [GitHub](https://github.com/microsoft/FLAML) · [官网](https://microsoft.github.io/FLAML/) · 组织维护

**面向开发者的轻量级 AutoML 与超参数调优 Python 库**

FLAML 是一个轻量级 Python 库，用于机器学习与 AI 操作的自动化：对分类、回归等常见任务在资源约束下进行模型选择与超参数优化，也可作为通用调优工具用于自定义函数、基础模型推理超参数、MLOps/LMOps 流水线配置。提供 scikit-learn 风格的估计器接口、zero-shot AutoML 默认超参设置，由微软研究院等多机构研究支撑，另有 ML.NET 中的 .NET 实现。支持 Python 3.10-3.14，autogen 模块已移出至独立仓库。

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

- scikit-learn 风格估计器接口，三行代码运行 AutoML
- 支持通用超参数调优，可处理异构评估成本与复杂约束/提前停止
- zero-shot AutoML：沿用 lightgbm/xgboost 训练 API 自动设定超参
- ML.NET 提供 .NET 实现

## 适用场景

- 对自定义数据快速完成分类/回归的模型选择与调参
- 为 XGBoost、LightGBM、随机森林等做快速超参数调优
- 对自定义函数或计算实验配置做通用调优
- 在 MLOps/LMOps 流水线中做经济高效的配置搜索

## 场景标签

 · 领域:机器学习/AutoML

## 证据(README 行号)

> L17: FLAML is a lightweight Python library for efficient automation of machine
> L21: - FLAML enables economical automation and tuning for ML/AI workflows, including model selection and hyperparameter 
> L23: - It supports fast and economical automatic tuning (e.g., inference hyperparameters for foundation models, configur

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FLAML 星数(近 14 点)"
    x-axis ["2026-11-01", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-12", "2026-11-14", "2026-11-16", "2026-11-19", "2026-11-23", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-04"]
    y-axis "stars" 4415 --> 4427
    line [4417, 4416, 4417, 4418, 4419, 4420, 4421, 4422, 4421, 4422, 4425, 4423, 4426, 4426]
```

2026-11-01 4,417 → 2026-12-04 4,426（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `73134f1cbce2` · [字段定义](../../DATASET.md)*
