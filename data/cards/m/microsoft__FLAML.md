# microsoft/FLAML

⭐ 4,443 · Jupyter Notebook · MIT · 推送 2026-12-22 · [GitHub](https://github.com/microsoft/FLAML) · [官网](https://microsoft.github.io/FLAML/) · 组织维护 · 中文 README

**给数据科学者用的轻量 AutoML 与超参调优 Python 库**

微软研究院等机构产出的轻量级 Python 库，对机器学习与 AI 工作流做经济化自动化：在资源约束下完成模型选择与超参优化，覆盖分类、回归等常见任务，也可作为通用调优工具用于基础模型推理参数、MLOps/LMOps 配置、数学/统计模型等大搜索空间问题（支持异构评估成本、约束与早停）。提供 scikit-learn 风格估计器、零样本 AutoML 默认超参接口与 tune.run 通用调优入口；另有 .NET 侧 ML.NET 实现。Python 3.10–3.14，附 Spark 4.2/4.3 支持；flaml.autogen 兼容入口已弃用。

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

- scikit-learn 风格三行代码启动 AutoML（AutoML.fit）
- 通用 tune.run 调优入口，支持约束、早停与异构评估成本
- zero-shot AutoML：沿用 lightgbm/xgboost 训练 API 自动设定超参
- FLAML 3.0 引入 AutoFE 特征工程、可导出 scikit-learn pipeline、MLflow 集成扩展

## 适用场景

- 在低算力下快速为分类/回归数据找到高质量模型
- 对 XGBoost、LightGBM、随机森林等做快速超参调优
- 为自定义函数或计算实验做通用超参搜索
- 在 MLOps 流程中自动化配置与调参

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L17: FLAML is a lightweight Python library for efficient automation of machine
> L21: - FLAML enables economical automation and tuning for ML/AI workflows, including model selection and hyperparameter 
> L23: - It supports fast and economical automatic tuning (e.g., inference hyperparameters for foundation models, configur

## 星数曲线

```mermaid
xychart-beta
    title "microsoft/FLAML 星数(近 15 点)"
    x-axis ["2026-11-24", "2026-11-25", "2026-11-27", "2026-11-29", "2026-12-03", "2026-12-05", "2026-12-09", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-22", "2026-12-23"]
    y-axis "stars" 4419 --> 4445
    line [4421, 4422, 4425, 4423, 4426, 4428, 4431, 4433, 4434, 4435, 4437, 4439, 4440, 4443, 4443]
```

2026-11-24 4,421 → 2026-12-23 4,443（+22）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `578085a028cf` · [字段定义](../../DATASET.md)*
