# sanderland/script_tok

⭐ 24 · Python · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/sanderland/script_tok) · 个人维护

**面向研究者的分词算法工具库：实现 BPE/Unigram/MinGram 等训练与评估**

论文配套代码库，提供基于 SCRIPT 编码的预分词与常规 UTF-8 字节分词工具，实现 BPE、Unigram（EM 训练、Trie、Viterbi 解码）、MinGram、PathPiece、ConvexTok 五类分词算法，支持多 worker 训练、预分词语料分区存储、压缩率与形态学评分评估，并附带复现四篇论文全部实验的脚本与 notebook。安装依赖 uv 管理；面向 NLP/tokenization 研究者，用于训练分词器与复现论文结果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 实现 BPE/Unigram/MinGram/PathPiece/ConvexTok 五类分词算法
- 多种预分词器：SCRIPT 编码、字符边界强制、GPT-4 风格正则+UTF-8
- paper_utils/ 提供四篇论文的完整复现脚本与表格/图表生成
- 预分词语料分区存储与 SQLite/Parquet 格式的语料计数管理

## 适用场景

- 训练多语言 BPE 或 Unigram 分词器并对比压缩率
- 复现分词相关论文的实验表格与图表
- 评估不同预分词方案的形态学对齐表现

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L3: This repository provides tools for tokenization, focused on SCRIPT encoding, but also supporting UTF-8.
> L4: It contains implementations for **BPE**, **Unigram**, **MinGram**, **PathPiece**, and **ConvexTok** tokenization alg
> L25: - **`tokenizers/`**: Tokenization algorithms

## 星数曲线

```mermaid
xychart-beta
    title "sanderland/script_tok 星数(近 4 点)"
    x-axis ["2026-11-27", "2026-12-18", "2026-12-25", "2026-12-26"]
    y-axis "stars" 21 --> 25
    line [22, 23, 24, 24]
```

2026-11-27 22 → 2026-12-26 24（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `655a9de499c3` · [字段定义](../../DATASET.md)*
