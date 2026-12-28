# speedyk-005/yasbd-lib

⭐ 40 · Python · MPL-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/speedyk-005/yasbd-lib) · [官网](https://deepwiki.com/speedyk-005/yasbd-lib) · 个人维护

**多语言规则式句子边界检测库：为 NLP 管线切句**

Python 编写的句子边界检测（SBD）库，采用两遍流水线：先宽松找出所有候选边界位置，再用 9 类中句模式（缩写、小数、人名缩写、引号嵌套、列表标记等）剔除误判；支持 39 种内置语言与外部语言包、流式输入与 lang=auto 自动检测，并提供 pysbd 直接替换适配器。面向生产 NLP 管线、RAG 分块与文本预处理场景，通过 pip 或源码安装，v1.x 冻结内置语言集，新语言以外部包分发。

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

- 两遍流水线：候选边界发现 + 9 类误判剔除模式
- 39 种内置语言，支持外部语言包扩展
- 流式处理：detect() 产出偏移量，segment() 产出句子文本
- pysbd drop-in 适配器与 StreamCleaner 文本清洗

## 适用场景

- RAG 分块前做干净的句子切分
- 新闻文章处理时保留 Dr./Inc.、小数、引用不被切碎
- OCR/爬取噪声文本先清洗再切句
- 命令行批量切分文档

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L27: **Y**et **A**nother **S**entence **B**oundary **D**etector is a pair of smart scissors for text. Pointer/offset eng
> L69: - **🤖 NLP Pipelines & Text Analytics**: A fast preprocessor for tokenizers, NER, and sentiment analysis across 39 l
> L70: - **📚 Document Chunking & RAG**: Clean sentence boundaries for vector database ingestion and retrieval-augmented ge

## 星数曲线

```mermaid
xychart-beta
    title "speedyk-005/yasbd-lib 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-09", "2026-12-10", "2026-12-28"]
    y-axis "stars" 36 --> 41
    line [37, 39, 40, 40]
```

2026-11-29 37 → 2026-12-28 40（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `b088fcd95f8e` · [字段定义](../../DATASET.md)*
