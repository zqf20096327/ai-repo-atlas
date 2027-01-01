# aasimansari1/fake-news-detector

⭐ 70 · Jupyter Notebook · MIT · 推送 2026-12-27 · [GitHub](https://github.com/aasimansari1/fake-news-detector) · [官网](https://github.com/aasimansari1/fake-news-detector) · 个人维护

**检测新闻真伪的 Web 应用：输入标题即输出真伪与置信度**

基于 Flask 的假新闻检测应用：用 TF-IDF 特征与 scikit-learn 训练 4 个模型（Passive Aggressive、Naive Bayes、Logistic Regression、Random Forest），训练时自动选择最优模型；输入标题或文章后返回 REAL/FAKE 判定、置信度、真假概率及触发判定的关键词方向。提供 POST /predict REST 接口、网页前端、训练可视化（准确率对比、混淆矩阵、ROC 曲线），并附 4 个 Jupyter 笔记本流程。默认为小样本数据集，README 建议替换为 Kaggle 更大数据集。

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

- 4 个 ML 模型对比，训练时自动选择最优模型
- 返回置信度、真假概率与影响判定的关键词
- POST /predict REST API，JSON 输入输出
- 附 EDA 到评估的 4 个 Jupyter 笔记本流程

## 适用场景

- 输入新闻标题快速查看真伪判定与置信度
- 为应用或浏览器扩展接入 /predict 接口
- 作为 NLP 分类教学与模型对比的实践项目

## 场景标签

 · 领域:NLP/内容真实性检测

## 证据(README 行号)

> L5: ### Paste any headline or article. Get an instant REAL / FAKE verdict with confidence score and linguistic evidence.
> L14: > FakeShield uses NLP and machine learning to classify news articles in milliseconds — with a confidence score, fak
> L19: - 4 models compared: Passive Aggressive, Naive Bayes, Logistic Regression, Random Forest

## 星数曲线

```mermaid
xychart-beta
    title "aasimansari1/fake-news-detector 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-18", "2027-01-01"]
    y-axis "stars" 68 --> 71
    line [69, 70, 70]
```

2026-12-03 69 → 2027-01-01 70（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `fb5cb200a01d` · [字段定义](../../DATASET.md)*
