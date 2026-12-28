# speedyk-005/yasbd-lib

⭐ 40 · Python · MPL-2.0 · 推送 2026-12-27 · [GitHub](https://github.com/speedyk-005/yasbd-lib) · [官网](https://deepwiki.com/speedyk-005/yasbd-lib) · 个人维护

**为 NLP/RAG 管线提供多语言规则式句子切分的 Python 库**

从零实现的规则式句子边界检测库（SBD），采用两遍流水线：第一遍过采所有可能边界，第二遍交叉核对 9 类以上句中模式剔除误报。支持 39 种语言、外部语言包扩展、流式处理大文档，提供 detect()（偏移量）与 segment()（句子串）两类 API 及 CLI 批量切分；附带 StreamCleaner 清洗 OCR/HTML 噪声，并提供 pysbd 直接替换适配器。v1.x 冻结内置语言集，新语言需以语言包形式分发。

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

- 两遍规则流水线：候选边界过采 + 9 类以上句中模式过滤
- 支持 39 种语言，内置语言集 v1.x 冻结，新语言走外部语言包
- 流式惰性处理：detect() 输出偏移、segment() 输出句子，可接文件流
- pysbd 直接替换适配器，另附 StreamCleaner 文本清洗与 CLI

## 适用场景

- RAG 入库前把文档切成干净的句子边界
- 新闻文章处理时保护 Dr.、小数、引文不被切碎
- tokenize/NER/情感分析等 NLP 管线的预处理
- OCR 或网页抓取噪声文本的清洗与切分

## 场景标签

 · 领域:NLP/文本处理

## 证据(README 行号)

> L27: **Y**et **A**nother **S**entence **B**oundary **D**etector is a pair of smart scissors for text. Pointer/offset eng
> L48: Nope!! It is a two-pass pipeline:
> L80: 39 languages supported.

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `538a8bfebb83` · [字段定义](../../DATASET.md)*
