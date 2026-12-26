# hexsyro/churn-boosting-showdown

⭐ 30 · Jupyter Notebook · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hexsyro/churn-boosting-showdown) · 个人维护

**同一流失预测任务上对比 XGBoost/LightGBM/CatBoost 的教学项目**

以 Telco 客户流失数据集（7,043 条）为统一任务，用同一数据与划分流程训练 XGBoost、LightGBM、CatBoost 三个梯度提升库，输出测试集指标表、验证损失曲线与训练耗时对比；含超参数网格调优、早停分析、阈值与召回讨论。提供可复现的数据加载→预处理→三库训练→评估流水线脚本、6 个 Kaggle 笔记本，并将预训练模型发布到 Hugging Face。定位为学习型项目，附"练习技能"清单。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个库在同一数据/同一划分下的指标、损失曲线与训练耗时对比
- 含调参、早停与过拟合分析（约 1,900 次额外拟合的网格搜索）
- 6 个按序组织的 Kaggle 笔记本覆盖提升理论与各库调优
- 预训练模型以 .joblib 发布于 Hugging Face，可 snapshot_download

## 适用场景

- 学习三大梯度提升库在同一分类任务上的行为差异
- 参考其流水线结构复现自己的表格数据分类实验
- 借助早停与损失曲线笔记理解过拟合现象

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L5: This project uses the Telco customer churn dataset (7,043 customers; contract type, tenure, internet service, monthl
> L99: ## 📊 Skills Practiced
> L107: |Train/validation/test discipline (tune on validation, score test once)|`src/preprocess.py`, `src/evaluate.py`|

## 星数曲线

```mermaid
xychart-beta
    title "hexsyro/churn-boosting-showdown 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-27 30 → 2026-12-26 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `09a590633bef` · [字段定义](../../DATASET.md)*
