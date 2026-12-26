# hexsyro/complaint-triage

⭐ 44 · Jupyter Notebook · 推送 2026-12-21 · [GitHub](https://github.com/hexsyro/complaint-triage) · 个人维护

**将消费者投诉文本分类到产品类别的模型项目**

基于 Consumer Complaints 公开数据集（10 类、5 万条平衡样本）构建的多分类文本分类项目：用 TF-IDF 向量化 `Issue` 字段，对比 MultinomialNB、Logistic Regression 与 LinearSVC，最终交付经 `CalibratedClassifierCV` 校准的 LinearSVC 模型，通过 `route_complaint(text)` 与 CLI 路由器对新投诉输出类别与置信度。README 同时报告混淆矩阵、错误类别分析，并明确指出测试集与训练集共享 issue 字符串导致分数偏高。面向学习文本分类流程的开发者，含 5 个 Kaggle 笔记本。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | — |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三个分类器基准对比（准确率/macro-F1/ROC-AUC/训练时间）
- LinearSVC 经 CalibratedClassifierCV 包装输出真实概率置信度
- 预训练模型发布于 Hugging Face（hexsyro/complaint-triage-model）
- 提供数据加载→预处理→训练→评估→CLI 路由的完整流水线

## 适用场景

- 把新的消费者投诉文本自动路由到对应产品类别
- 学习 TF-IDF 文本分类与模型校准的完整流程
- 查看高维稀疏文本上不同分类器的基准表现

## 场景标签

 · 领域:NLP/文本分类

## 证据(README 行号)

> L5: This project uses a public consumer complaints dataset (real-world text complaints tagged with a product/department 
> L44: 5. **Calibrated confidence, with a catch:** `LinearSVC` has no `predict_proba`, so the final model is wrapped in `C

## 星数曲线

```mermaid
xychart-beta
    title "hexsyro/complaint-triage 星数(近 3 点)"
    x-axis ["2026-11-27", "2026-12-16", "2026-12-26"]
    y-axis "stars" 43 --> 46
    line [45, 44, 44]
```

2026-11-27 45 → 2026-12-26 44（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-22 · 置信度 high · 依据 README sha `0615dfa93109` · [字段定义](../../DATASET.md)*
