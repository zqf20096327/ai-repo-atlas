# xRiskLab/xBooster

⭐ 58 · Python · MIT · 推送 2026-10-24 · [GitHub](https://github.com/xRiskLab/xBooster) · 组织维护

**信用评分场景的评分卡构建库，将梯度提升树转为可解释评分**

面向信用评分任务的 Python 库，将 XGBoost、LightGBM、CatBoost 训练的分类模型转换为对数（点数）评分系统，并提供可解释性工具套件：拆分节点的 WOE/IV 统计、树可视化、全局与局部特征重要性、SHAP 打分。支持将评分卡生成为 SQL 查询用于部署，支持冻结基础树追加新树的微调流程，以及将复杂树规则简化为区间规则的 interval scorecard。CatBoost 支持标注为实验性，功能受限（无 SQL 生成、无局部重要性等）。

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

- 将分类模型转换为对数（点数）评分系统
- WOE/IV 拆分统计、树可视化、全局与局部特征重要性
- SHAP 打分：原生提取，无需外部 shap 包
- 评分卡可生成为 SQL 查询用于部署

## 适用场景

- 为信用风险模型构建可解释的评分卡
- 在 max_depth>1 的提升树模型上做 SHAP 打分解释
- 将评分卡以 SQL 形式部署到数据仓库
- 对新数据做增量微调并重建评分卡

## 场景标签

`金融量化` · 领域:学习与行业

## 证据(README 行号)

> L15: A scorecard framework for credit scoring tasks with gradient-boosted decision trees (XGBoost, LightGBM, and CatBoos
> L16: xbooster allows to convert a classification model into a logarithmic (point) scoring system.

## 星数曲线

```mermaid
xychart-beta
    title "xRiskLab/xBooster 星数(近 2 点)"
    x-axis ["2026-11-08", "2026-12-08"]
    y-axis "stars" 57 --> 59
    line [58, 58]
```

2026-11-08 58 → 2026-12-08 58（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4dec0c52e99e` · [字段定义](../../DATASET.md)*
