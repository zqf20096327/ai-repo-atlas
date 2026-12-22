# tiborequiem/framelens

⭐ 70 · Jupyter Notebook · 推送 2026-12-11 · [GitHub](https://github.com/tiborequiem/framelens) · 个人维护

**逐句检测新闻媒体偏见的可解释机器学习工作台**

基于 BABE 专家标注数据集的 Python 工作台：将偏见检测处理为句子级二分类任务，用防泄漏的 Scikit-learn NLP 管线（TF-IDF + LogisticRegression 等 4 种分类器经 StratifiedGroupKFold 交叉验证与 GridSearchCV 调参）生成句子级预测，并通过线性系数归因给出全局特征权重与逐句 n-gram 贡献高亮。交互界面为 Neobrutalist 风格的 Streamlit 仪表盘，含文章分析、全局 XAI、基准表三个标签页。语料限于 BABE 覆盖的英语美/西方新闻源。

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

- 句子级偏见预测与置信度、n-gram 术语高亮（tfidf_value × weight 归因）
- 全局 XAI 系数探索器（top_n 5–25 可调）与 3D 句子置信度投影
- 防泄漏交叉验证审计：跨折零共享文章 ID，735 句测试集保持未触碰
- 基于 BABE（EMNLP 2021）3,673 句清洗数据集

## 适用场景

- 逐句分析新闻文章中与偏见相关的语言模式
- 查看模型学到的全局特征权重以理解分类依据
- 复现交叉验证实验与特征消融分析

## 场景标签

 · 领域:自然语言处理/媒体分析

## 证据(README 行号)

> L10: FrameLens is an **explainable machine learning workbench** that analyzes news articles sentence by sentence to surf
> L16: FrameLens treats bias detection as a **binary sentence-level classification** task (`0 = Non-biased`, `1 = Biased`)
> L158: - **Spinde, T., Plank, M., Krieger, J.-D., Ruas, T., Gipp, B., & Aizawa, A.** (2021). *Neural Media Bias Detection

## 星数曲线

```mermaid
xychart-beta
    title "tiborequiem/framelens 星数(近 12 点)"
    x-axis ["2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-22"]
    y-axis "stars" 0 --> 76
    line [6, 36, 46, 50, 52, 58, 60, 61, 65, 67, 70, 70]
```

2026-12-06 6 → 2026-12-22 70（+64）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `8ccfa5250d82` · [字段定义](../../DATASET.md)*
