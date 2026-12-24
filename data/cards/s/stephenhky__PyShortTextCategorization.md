# stephenhky/PyShortTextCategorization

⭐ 474 · Python · MIT · 推送 2026-12-23 · [GitHub](https://github.com/stephenhky/PyShortTextCategorization) · [官网](https://pypi.org/project/shorttext/) · 个人维护

**短文本分类与挖掘的 Python 库，提供多种表示与分类算法**

名为 shorttext 的 Python 包，面向短文本的有监督与无监督学习。因短文本词稀疏、信息量少，包内先构建中间表示（主题模型、词嵌入）再输入分类算法。特性包括文本预处理、预训练词嵌入、gensim 主题模型（LDA/LSI/随机投影）与自编码器、余弦距离分类、神经网络分类（ConvNet、C-LSTM）、最大熵分类、短语差异度量（soft Jaccard、WMD）、字符级 seq2seq 与拼写纠正，并附带示例数据。运行于 Python 3.11-3.13，通过 pip 安装，使用 Keras 3 多后端需自行安装 torch/jax/tensorflow 之一。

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

- 主题模型与词嵌入两类中间表示，衔接短文本分类
- 提供 ConvNet、C-LSTM、最大熵、余弦距离等多种分类器
- 短语差异度量：soft Jaccard（Damerau-Levenshtein）与 WMD
- Keras 3 多后端（torch/jax/tensorflow）可配置

## 适用场景

- 对短文本（如标题、关键词）做监督分类
- 用 LDA/LSI 对短文本做主题建模
- 短文本间的相似度度量与拼写纠正

## 场景标签

 · 领域:自然语言处理/机器学习

## 证据(README 行号)

> L14: This package `shorttext` is a Python package that facilitates supervised and unsupervised
> L19: of these representations, including topic modeling and word-embedding algorithms.
> L27: - `gensim` topic models (LDA, LSI, Random Projections) and autoencoder;

## 星数曲线

```mermaid
xychart-beta
    title "stephenhky/PyShortTextCategorization 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-12-13", "2026-12-24"]
    y-axis "stars" 472 --> 475
    line [474, 473, 474, 474]
```

2026-11-25 474 → 2026-12-24 474（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `126ddef32110` · [字段定义](../../DATASET.md)*
