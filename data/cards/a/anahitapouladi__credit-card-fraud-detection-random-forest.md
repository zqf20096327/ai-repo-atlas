# anahitapouladi/credit-card-fraud-detection-random-forest

⭐ 3 · Jupyter Notebook · 推送 2026-11-17 · [GitHub](https://github.com/anahitapouladi/credit-card-fraud-detection-random-forest) · [官网](https://www.kaggle.com/code/anahitapouladi/credit-card-fraud-detection-random-forest) · 个人维护

**信用卡欺诈检测学习项目：对比随机森林与逻辑回归基线并分析阈值**

一个以教育为目的的分析项目，基于 Kaggle 上的 ULB/Worldline 信用卡交易数据集（284,807 条、492 例欺诈）训练标准化逻辑回归基线与随机森林，用分层划分的训练/验证/测试集比较平均精度（AP）、精确率-召回率曲线、ROC-AUC 等指标，并仅在验证集上选择决策阈值。仓库提供 Jupyter notebook、requirements.txt、方法论文档与 9 张已保存的图表输出；README 明确声明这不是生产级欺诈检测系统，且数据集不含在仓库内，需自行从 Kaggle 获取。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 随机森林与逻辑回归基线的指标对比（AP、ROC-AUC、precision-recall）
- 仅基于验证集的阈值选择（≈0.5463），并给出测试集召回率的 Wilson 区间
- 9 张 notebook 保存图表：PR 曲线、混淆矩阵、特征重要性等
- 删除 1,081 条精确重复行（含 19 条欺诈）并文档化该选择

## 适用场景

- 学习不平衡二分类中精确率-召回率与阈值权衡的分析流程
- 参考如何在验证集上做阈值选择并报告测试集结果
- 了解数据去重、分层划分等方法论决策及其局限

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: **A learning project about what happens when fraud is rare — and why accuracy alone is misleading.**
> L7: > **Scope:** Educational portfolio analysis of historical, anonymized transactions. This is **not** a production fra

## 星数曲线

```mermaid
xychart-beta
    title "anahitapouladi/credit-card-fraud-detection-random-forest 星数(近 2 点)"
    x-axis ["2026-11-30", "2026-12-02"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-11-30 3 → 2026-12-02 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-30 · 置信度 high · 依据 README sha `5c51f71dbf3d` · [字段定义](../../DATASET.md)*
