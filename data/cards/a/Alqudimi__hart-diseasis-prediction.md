# Alqudimi/hart-diseasis-prediction

⭐ 18 · Jupyter Notebook · MIT · 推送 2026-12-03 · [GitHub](https://github.com/Alqudimi/hart-diseasis-prediction) · 个人维护

**用临床数据训练并评估多种心脏病预测模型的项目**

基于 hart_diseasis.csv 临床数据集的机器学习项目，实现训练与评估五种模型：逻辑回归、KNN、决策树、随机森林、XGBoost。项目按 data/notebooks/src/utils/doc 组织，含原始与处理后数据目录、每模型一个 Jupyter notebook、可复用的数据处理与评估代码。通过 requirements.txt 安装依赖，用 Jupyter notebook 运行训练与评估，输出准确率指标并支持输入新值进行预测。README 未说明数据集来源与部署方式。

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

- 五种分类模型：逻辑回归/KNN/决策树/随机森林/XGBoost
- 每个模型对应独立 Jupyter notebook 训练与评估
- src/utils 提供可复用的数据处理与评估代码
- 支持输入新值生成预测结果

## 适用场景

- 学习心脏病分类模型的训练与评估流程
- 复用其数据预处理脚本处理类似临床数据
- 运行 notebook 对新样本做疾病风险预测

## 场景标签

`教程课程` · 领域:学习与行业

## 证据(README 行号)

> L3: هذا المشروع يهدف إلى تدريب وتقييم نماذج مختلفة لتعلم الآلة للتنبؤ بأمراض القلب باستخدام مجموعة بيانات `hart_diseasis
> L18: - الانحدار اللوجستي (Logistic Regression)
> L53: - إمكانية إدخال قيم جديدة للتنبؤ وعرض نتيجة التنبؤ.

## 星数曲线

```mermaid
xychart-beta
    title "Alqudimi/hart-diseasis-prediction 星数(近 2 点)"
    x-axis ["2026-12-04", "2026-12-08"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-12-04 18 → 2026-12-08 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-04 · 置信度 high · 依据 README sha `fa11cf2e9431` · [字段定义](../../DATASET.md)*
