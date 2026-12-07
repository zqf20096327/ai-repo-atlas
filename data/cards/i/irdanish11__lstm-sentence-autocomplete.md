# irdanish11/lstm-sentence-autocomplete

⭐ 27 · Python · 推送 2026-12-05 · [GitHub](https://github.com/irdanish11/lstm-sentence-autocomplete) · 个人维护

**面向开发者的词级 LSTM 句子自动补全模型与流水线**

词级 LSTM 语言模型项目：输入维护请求的前几个词，返回按概率排序的多个完整句子建议或预测后续词。覆盖从原始语料清洗（去重、去噪、低频词过滤，43.7 万行减至 12.6 万行）、滑窗训练（3 词→下一词）、树搜索生成多条排序建议，到导出 1.97 MB frozen TF graph 用于生产推理的完整路径。模型刻意保持较小以在 CPU 上快速计算。训练数据私有未包含，用户可用自己的 CSV 语料训练。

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

- 词级 LSTM 语言模型，生成多条按概率排序的句子补全建议
- 语料清洗流水线：去重、缩写展开、长度与低频词过滤
- 树搜索扩展 top-k 词生成候选句并按概率乘积打分
- 导出 frozen TensorFlow graph（.pb），推理不依赖 Keras

## 适用场景

- 为表单输入场景提供句子自动补全
- 在自己的文本语料上训练下一个词预测模型
- 学习小型 LSTM 语言模型的训练与导出流程

## 场景标签

`AI 写作` · 领域:内容生成

## 证据(README 行号)

> L3: A word-level LSTM language model that suggests how to finish a sentence while someone is typing. Given the first few
> L5: The project covers the whole path: cleaning a raw text corpus, training a small language model, searching for multip

## 星数曲线

```mermaid
xychart-beta
    title "irdanish11/lstm-sentence-autocomplete 星数(近 2 点)"
    x-axis ["2026-12-06", "2026-12-07"]
    y-axis "stars" 26 --> 28
    line [27, 27]
```

2026-12-06 27 → 2026-12-07 27（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `24886859f849` · [字段定义](../../DATASET.md)*
