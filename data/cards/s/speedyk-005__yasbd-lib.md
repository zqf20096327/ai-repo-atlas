# speedyk-005/yasbd-lib

⭐ 40 · Python · MPL-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/speedyk-005/yasbd-lib) · [官网](https://deepwiki.com/speedyk-005/yasbd-lib) · 个人维护

**面向 NLP 管线的多语言规则句子边界检测库**

从零实现的指针式规则 SBD 库，采用两遍管线：先过宽收集候选边界，再用 9+ 类句中模式（缩写、称谓、小数、引号嵌套、目录点线等）剔除误判，支持 39 种语言与运行时语言切换，v1.x 冻结内置语言集、新语言通过外部语言包分发。提供 pysbd 兼容适配器，可无重构替换；detect() 输出边界偏移、segment() 输出句子串，支持流式处理大文档；另附 StreamCleaner 文本清洗与 CLI。源自 chunklet-py 项目。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MPL-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 两遍管线：候选边界过宽收集 + 9+ 句中模式剔除误判
- 支持 39 种语言，运行时切换，语言规则全局缓存
- 提供 pysbd drop-in 适配器，无需重构即可替换
- 流式惰性处理大文档，附 StreamCleaner 清洗与 CLI

## 适用场景

- 新闻文章切句，保留 Dr.、小数、引用不被切碎
- 为 RAG 向量库入库与检索做文档分块的句子切分
- 作为 NER、情感分析等管线的快速预处理
- OCR/抓取噪声文本先清洗再切分

## 场景标签

 · 领域:自然语言处理/文本处理

## 证据(README 行号)

> L27: **Y**et **A**nother **S**entence **B**oundary **D**etector is a pair of smart scissors for text. Pointer-based, fro
> L69: - **🤖 NLP Pipelines & Text Analytics**: A fast preprocessor for tokenizers, NER, and sentiment analysis across 39 l
> L143: Tested against 7 competitors (pysbd, sentencex, sentsplit, nupunkt, blingfire, sentence-splitter, spaCy-sentencize

## 星数曲线

```mermaid
xychart-beta
    title "speedyk-005/yasbd-lib 星数(近 6 点)"
    x-axis ["2026-11-12", "2026-11-19", "2026-11-25", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 34 --> 41
    line [35, 36, 37, 39, 40, 40]
```

2026-11-12 35 → 2026-12-11 40（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `58786977b0bc` · [字段定义](../../DATASET.md)*
