# stephenhky/PyShortTextCategorization

⭐ 474 · Python · MIT · 推送 2026-12-18 · [GitHub](https://github.com/stephenhky/PyShortTextCategorization) · [官网](https://pypi.org/project/shorttext/) · 个人维护

**面向开发者的 Python 短文本分类与文本挖掘库**

shorttext 是一个 Python 包，支持对短文本做监督与无监督学习。由于短文本词稀疏、信息不足，包提供中间表示（主题模型、词嵌入）后再输入分类算法。功能覆盖文本预处理、预训练词嵌入、gensim 主题模型（LDA/LSI/随机投影）与自编码器、scikit-learn 监督学习、余弦距离分类、神经网络分类（ConvNet、C-LSTM）、最大熵分类、短语差异度量（soft Jaccard、WMD）、字符级 seq2seq 与拼写纠正。运行于 Python 3.11–3.13，基于 Keras 3 需自行安装后端。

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

- 支持主题模型（LDA/LSI/随机投影）与词嵌入作为短文本中间表示
- 提供多种分类器：余弦距离、神经网络（ConvNet/C-LSTM）、最大熵
- 包含 soft Jaccard 与 Word Mover's Distance 等短语差异度量
- 提供字符级 seq2seq 学习与拼写纠正

## 适用场景

- 对短文本（如标题、关键词）做分类
- 为短文本构建主题模型或词嵌入表示
- 计算短语间相似度与拼写纠正

## 场景标签

 · 领域:自然语言处理/机器学习

## 证据(README 行号)

> L14: This package `shorttext` is a Python package that facilitates supervised and unsupervised
> L18: any classification algorithm. In this package, it facilitates various types
> L30: - neural network classification (including ConvNet, and C-LSTM);

## 星数曲线

```mermaid
xychart-beta
    title "stephenhky/PyShortTextCategorization 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-13", "2026-12-19"]
    y-axis "stars" 472 --> 475
    line [474, 473, 474, 474]
```

2026-11-20 474 → 2026-12-19 474（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `f7ab18b3b386` · [字段定义](../../DATASET.md)*
