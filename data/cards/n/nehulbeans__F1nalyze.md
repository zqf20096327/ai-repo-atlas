# nehulbeans/F1nalyze

⭐ 10 · Jupyter Notebook · MIT · 推送 2026-12-01 · [GitHub](https://github.com/nehulbeans/F1nalyze) · [官网](https://f1nalyze.streamlit.app/) · 组织维护

**Kaggle F1 Datathon 参赛项目：预测 F1 车手完赛名次**

在 Kaggle F1nalyze Formula 1 Datathon 中开发的机器学习项目，基于历史比赛数据预测 F1 车手的完赛名次。使用 train/test/validation 三个 CSV 数据集，进行缺失值处理（删除 \\N 过多的列、众数填充）、LabelEncoder 类别编码与特征选择后，训练并对比决策树、随机森林、逻辑回归三种分类模型，以 RMSE 评估并生成预测 CSV 提交；团队最终在 50 支队伍中排第 23 名。代码通过 Google Colab 笔记本交互运行。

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

- 三种分类模型对比：决策树、随机森林、逻辑回归
- 缺失值处理、LabelEncoder 编码与特征选择的完整预处理流程
- 以 RMSE 评估模型并输出三个预测 CSV 文件
- 通过 Google Colab 在线交互运行

## 适用场景

- 学习表格数据比赛型机器学习项目的完整流程
- 参考体育赛事结果预测的建模方法
- 了解数据预处理与模型评估（RMSE）的实践示例

## 场景标签

 · 领域:数据科学/体育分析

## 证据(README 行号)

> L5: This project, **F1nalyze**, was developed as part of the F1nalyze - Formula 1 Datathon on Kaggle. The goal of the pr
> L33: We experimented with three different machine learning models to predict driver standings:

## 星数曲线

```mermaid
xychart-beta
    title "nehulbeans/F1nalyze 星数(近 2 点)"
    x-axis ["2026-12-05", "2026-12-06"]
    y-axis "stars" 9 --> 11
    line [10, 10]
```

2026-12-05 10 → 2026-12-06 10（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `631cd72c465a` · [字段定义](../../DATASET.md)*
