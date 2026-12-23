# hexsyro/loan-default-detective

⭐ 56 · Jupyter Notebook · MIT · 推送 2026-12-21 · [GitHub](https://github.com/hexsyro/loan-default-detective) · 个人维护

**用 6 种 ML 模型预测 135 万笔贷款违约并对比评估**

基于 Lending Club 公开放贷数据集（约 135 万条）的分析项目：并行运行两个预测任务——分类（是否会违约，使用 Logistic Regression、决策树、随机森林、SVM、KNN、朴素贝叶斯）与回归（利率预测，线性回归），所有分类器在同一保留测试集上以统一指标比较。提供数据加载、预处理、训练与评估的脚本流水线和 6 个按序阅读的 Kaggle notebook，重点演示类别不平衡下准确率指标的局限、ROC-AUC 的使用，以及事后识别并剔除数据泄漏列（recoveries）的过程。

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

- 6 个分类器在同一测试集（203,154 条、19.5% 违约率）上统一指标对比
- 数据泄漏案例复盘：recoveries 列导致 AUC 虚高至 0.90，剔除后为 0.71
- 提供随机森林与逻辑回归预训练模型，可通过 Hugging Face Hub 下载
- git clone + requirements.txt 即可运行，notebook 可在 Kaggle 打开

## 适用场景

- 学习在类别不平衡场景下如何选择和解读评估指标
- 了解数据泄漏如何虚高模型表现及其排查过程
- 复现贷款违约预测的完整流水线（清洗→预处理→训练→评估）

## 场景标签

`金融量化` `模型评测` `教程课程` · 领域:评测与运维

## 证据(README 行号)

> L5: This project uses a public lending dataset (loan amount, interest rate, installment, debt-to-income, revolving utili
> L97: 4. **Train and evaluate the classifiers**

## 星数曲线

```mermaid
xychart-beta
    title "hexsyro/loan-default-detective 星数(近 4 点)"
    x-axis ["2026-11-24", "2026-12-09", "2026-12-16", "2026-12-23"]
    y-axis "stars" 55 --> 59
    line [58, 57, 56, 56]
```

2026-11-24 58 → 2026-12-23 56（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `bf0d08f9a493` · [字段定义](../../DATASET.md)*
