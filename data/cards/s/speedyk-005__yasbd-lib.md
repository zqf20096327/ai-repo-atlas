# speedyk-005/yasbd-lib

⭐ 40 · Python · MPL-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/speedyk-005/yasbd-lib) · [官网](https://deepwiki.com/speedyk-005/yasbd-lib) · 个人维护

**面向 NLP/RAG 管线的多语言规则式句子边界检测库**

从零实现的指针式、规则驱动句子边界检测器，提供 detect()（输出边界偏移）与 segment()（输出句子字符串）两套 API，支持流式惰性处理大文档与运行时切换语言。核心为两遍流水线：先宽召回候选边界，再用 9+ 类句中模式过滤误切。内置 39 种语言配置，v1.x 冻结内置语言集、新语言走外部语言包；附 StreamCleaner 文本清洗组件、CLI 与 pysbd 直替适配器。源自 chunklet-py 项目。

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

- 两遍流水线：候选边界宽召回 + 9+ 类句中模式过滤误切
- 内置 39 种语言配置，支持外部语言包扩展
- 流式惰性处理，detect() 输出偏移、segment() 输出句子
- pysbd 直替适配器与 StreamCleaner 清洗组件

## 适用场景

- RAG 入库前把文档切成干净的句子边界
- 新闻文章处理时避免把 Dr.、小数点误切为句子边界
- OCR/爬取的脏文本先清洗再分句
- 命令行一次性批量分句文本文件

## 场景标签

`文档解析` · 领域:知识与检索

## 证据(README 行号)

> L27: **Y**et **A**nother **S**entence **B**oundary **D**etector is a pair of smart scissors for text. Pointer-based, fro
> L69: - **🤖 NLP Pipelines & Text Analytics**: A fast preprocessor for tokenizers, NER, and sentiment analysis across 39 l
> L70: - **📚 Document Chunking & RAG**: Clean sentence boundaries for vector database ingestion and retrieval-augmented ge

## 星数曲线

```mermaid
xychart-beta
    title "speedyk-005/yasbd-lib 星数(近 5 点)"
    x-axis ["2026-11-22", "2026-11-25", "2026-12-09", "2026-12-10", "2026-12-21"]
    y-axis "stars" 35 --> 41
    line [36, 37, 39, 40, 40]
```

2026-11-22 36 → 2026-12-21 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `f0d2574d890a` · [字段定义](../../DATASET.md)*
