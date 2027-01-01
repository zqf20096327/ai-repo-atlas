# farhanshn/lung-cancer

⭐ 4 · Jupyter Notebook · MIT · 推送 2026-12-29 · [GitHub](https://github.com/farhanshn/lung-cancer) · 个人维护

**基于问卷数据用 scikit-learn 预测肺癌的学习项目**

一个练习性质的分类项目：在 309 行、15 个特征的肺癌问卷数据集（去重后 276 行）上进行数据探索、预处理，并用 scikit-learn 比较逻辑回归、随机森林、SVM 与基线模型的 5 折交叉验证表现。以 Jupyter Notebook 形式提供，通过 pip 安装依赖后运行。README 明确声明其数据小且不均衡、来自自报问卷，结果不适用于真实患者，不是诊断工具。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 数据探索、预处理与多模型对比的完整 notebook 流程
- 报告 5 折交叉验证的准确率、平衡准确率与 ROC-AUC
- 声明数据规模小、不均衡，结果不适用于真实患者

## 适用场景

- 学习 scikit-learn 分类建模的完整流程
- 参考小型不均衡医疗问卷数据的预处理方式
- 了解模型对比与交叉验证的实践示例

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: A practice project: exploration, preprocessing and classification on survey data. **Not a diagnostic tool.**
> L13: ## Results (5-fold cross-validation on the training set)

## 星数曲线

```mermaid
xychart-beta
    title "farhanshn/lung-cancer 星数(近 3 点)"
    x-axis ["2026-12-27", "2026-12-31", "2027-01-01"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-27 3 → 2027-01-01 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `446ea3755ded` · [字段定义](../../DATASET.md)*
