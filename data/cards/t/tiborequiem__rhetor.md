# tiborequiem/rhetor

⭐ 73 · Jupyter Notebook · 推送 2026-12-22 · [GitHub](https://github.com/tiborequiem/rhetor) · 个人维护

**研究者用 Scikit-learn 做新闻文本句子级偏见检测与解释**

基于 BABE 专家标注数据集（3,673 句）的媒体偏见检测工作台：将偏见判定作为句子级二分类任务，用 TF-IDF + LogisticRegression 等四个分类器经防泄漏的 5 折分层组交叉验证与 GridSearchCV 调参，并以 Streamlit 仪表盘呈现文章分析、全局系数解释与基准对比。README 记录了数据清洗、重复行审计、特征消融实验及未触碰的 735 句保留测试集，并明确声明模型只反映训练语料中的语言模式关联，不判定事实真伪。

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

- 四个分类器经防泄漏 5 折交叉验证基准对比（Macro F1 约 0.70-0.72）
- 两层 XAI：全局系数柱状图与句子级 n-gram 贡献归因
- 数据泄漏审计将跨折重复语句清零，保留测试集未参与任何调参
- 内置 3D 句子置信度投影可视化

## 适用场景

- 粘贴新闻文本查看句子级偏见预测与置信度
- 浏览 TF-IDF 系数了解与偏见相关的语言特征
- 复现数据清洗、消融与交叉验证实验流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L10: Rhetor is an **explainable machine learning workbench** that analyzes news articles sentence by sentence to surface
> L16: Rhetor treats bias detection as a **binary sentence-level classification** task (`0 = Non-biased`, `1 = Biased`) co

## 星数曲线

```mermaid
xychart-beta
    title "tiborequiem/rhetor 星数(近 4 点)"
    x-axis ["2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26"]
    y-axis "stars" 71 --> 75
    line [72, 74, 73, 73]
```

2026-12-23 72 → 2026-12-26 73（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 mid · 依据 README sha `d4f2f709530d` · [字段定义](../../DATASET.md)*
