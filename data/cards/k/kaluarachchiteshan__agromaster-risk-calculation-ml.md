# kaluarachchiteshan/agromaster-risk-calculation-ml

⭐ 3 · Jupyter Notebook · MIT · 推送 2026-12-30 · [GitHub](https://github.com/kaluarachchiteshan/agromaster-risk-calculation-ml) · 组织维护

**面向印度批发市场的蔬菜7天降价风险分类ML项目**

University of Ruhuna 的机器学习课程项目：基于 AGMARKNET 公开批发价格数据（Kaggle 数据集，2001–2026），对五种易腐蔬菜（番茄、洋葱、马铃薯、茄子、青辣椒）预测7天后价格下跌风险等级（Low/Medium/High）。使用仅价格历史、地点与日历特征的25个特征，调优并对比5种监督算法与2个基线，采用严格时序划分与扩展窗口验证，含 SHAP 解释与10个按序运行的 Jupyter Notebook。数据不入库，需经 Notebook 从 Kaggle 下载约1.4 GB。README 明确列出模型在 macro F1 上未超过持续性基线等局限。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7天降价风险三分类，覆盖5种蔬菜、787个市场、2605个价格序列
- 5种算法（含 XGBoost、Random Forest）与2个基线的时序对比评估
- 扩展窗口验证 + SHAP（TreeSHAP）解释与误差分析
- 10个按序执行的 Notebook，支持 Google Colab 一键运行

## 适用场景

- 学习农业价格风险分类的完整端到端 ML 流程
- 复现时序验证下的多模型对比实验
- 用自己的价格数据测试已训练模型（Notebook 10）

## 场景标签

`数据分析` · 领域:效率与自动化

## 证据(README 行号)

> L15: This project classifies the price-decline risk of a commodity in an Indian wholesale market (mandi) as **Low**, **M
> L17: Five supervised algorithms are tuned and compared against two simple baselines under a strictly chronological evalu

## 星数曲线

```mermaid
xychart-beta
    title "kaluarachchiteshan/agromaster-risk-calculation-ml 星数(近 2 点)"
    x-axis ["2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-31 3 → 2027-01-01 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `f6a7af7926ad` · [字段定义](../../DATASET.md)*
