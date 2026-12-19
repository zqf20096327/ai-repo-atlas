# speedyk-005/yasbd-lib

⭐ 40 · Python · MPL-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/speedyk-005/yasbd-lib) · [官网](https://deepwiki.com/speedyk-005/yasbd-lib) · 个人维护

**为 NLP/RAG 流水线提供多语言规则式句子边界检测的 Python 库**

从零实现的指针式句子边界检测库，采用两遍流水线：先过筛所有候选边界位置，再交叉比对 9 类句中模式（缩写、头衔、引号嵌套、目录点线等）剔除误判。内置 39 种语言规则，支持流式处理大文档、运行时切换语言与 auto 自动检测，并提供 pysbd 直接替换适配器与 CLI。v1.x 冻结内置语言集，新语言以外置语言包分发；语言检测与规范化需另行安装可选依赖。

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

- 两遍流水线：候选边界过筛 + 9 类句中模式交叉剔除误判
- 39 种语言内置规则，支持外置语言包扩展
- detect() 输出边界偏移、segment() 输出句子字符串，支持流式懒处理
- 提供 pysbd 直接替换适配器与 CLI 批量分句

## 适用场景

- RAG 入库前做干净的句子级分块
- 新闻文章切分时不切断 Dr.、小数、引用等结构
- OCR/噪声文本先清洗再分句
- 作为分词、NER、情感分析前的预处理步骤

## 场景标签

 · 领域:自然语言处理/文本处理

## 证据(README 行号)

> L27: **Y**et **A**nother **S**entence **B**oundary **D**etector is a pair of smart scissors for text. Pointer-based, fro
> L69: - **🤖 NLP Pipelines & Text Analytics**: A fast preprocessor for tokenizers, NER, and sentiment analysis across 39 l

## 星数曲线

```mermaid
xychart-beta
    title "speedyk-005/yasbd-lib 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-25", "2026-12-09", "2026-12-10", "2026-12-19"]
    y-axis "stars" 35 --> 41
    line [36, 37, 39, 40, 40]
```

2026-11-20 36 → 2026-12-19 40（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `000ead015700` · [字段定义](../../DATASET.md)*
