# brunocampos01/porto-seguro-safe-driver-prediction

⭐ 13 · Python · MIT · 推送 2026-12-11 · [GitHub](https://github.com/brunocampos01/porto-seguro-safe-driver-prediction) · [官网](https://www.kaggle.com/c/porto-seguro-safe-driver-prediction) · 个人维护

**Kaggle 车险索赔概率预测竞赛的 Python 建模方案**

面向 Kaggle「Porto Seguro Safe Driver Prediction」竞赛的项目：用监督学习预测驾驶员次年发起车险索赔的概率，评测指标为归一化基尼系数（2*AUC-1）。工作流程覆盖数据探索、数据清洗、特征选择、建模与评估，封装在一个 Jupyter notebook 中，运行后生成提交文件 data/kaggle_submission.csv。使用 Random Forest 与 XGBoost 两种算法，requirements.txt 以哈希锁定 Python 3.8 环境，notebook 亦在 Python 3.13 与新版 pandas/scikit-learn/xgboost 下执行过。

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

- notebook 覆盖数据探索、清洗、特征选择、建模与评估全流程
- 使用 Random Forest 与 XGBoost 两种算法
- requirements.txt 以 --require-hashes 锁定原始 Python 3.8 环境
- 评测指标为归一化基尼系数（2*AUC-1）

## 适用场景

- 参加 Porto Seguro 车险索赔预测 Kaggle 竞赛并生成提交文件
- 学习保险数据的清洗与特征选择流程
- 复现 Random Forest / XGBoost 二分类建模流程

## 场景标签

 · 领域:数据科学/机器学习

## 证据(README 行号)

> L13: Use supervised learning to predict the probability that a driver will file an auto insurance claim in the next year
> L20: - Random Forest
> L29: 3. Open the notebook porto_seguro_safe_driver.ipynb (data exploration, data cleansing, feature selection, modeling 

## 星数曲线

```mermaid
xychart-beta
    title "brunocampos01/porto-seguro-safe-driver-prediction 星数(近 3 点)"
    x-axis ["2026-12-13", "2026-12-22", "2026-12-23"]
    y-axis "stars" 11 --> 14
    line [12, 13, 13]
```

2026-12-13 12 → 2026-12-23 13（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `2f098530ee3f` · [字段定义](../../DATASET.md)*
