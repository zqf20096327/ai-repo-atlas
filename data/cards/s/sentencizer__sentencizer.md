# sentencizer/sentencizer

⭐ 50 · Go · MIT · 推送 2027-01-01 · [GitHub](https://github.com/sentencizer/sentencizer) · [官网](https://gosbd.pages.dev/) · 组织维护

**Go 语言的规则式句子切分库，面向 RAG 构建者**

用 Go 编写的句子边界消歧（sentence splitting）库，思路移植自 pySBD 与 pragmatic_segmenter，采用规则方法、开箱即用，无需外部模型。提供句子切分、无损切分、按语言配置标点规则，以及清理噪声文本的 Clean 功能（处理不规则换行、目录、URL、HTML 标签等）。支持长引号内允许切分的可配置选项。经 go get 安装，MIT 许可；语言支持表中标注中/英/日/俄等 6 种语言已支持，其余为 Planned。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 规则式句子切分，开箱即用，不依赖外部模型
- 无损切分：不修改原文内容
- Text Cleaning：处理换行、目录、URL、HTML 标签等噪声
- 按语言配置标点规则，支持 6 种语言并寻求社区扩展

## 适用场景

- 在 Go 中构建 RAG 系统时做文本预处理与句子切分
- NLP 流水线中的句子边界检测环节
- 清理含 URL、HTML 标签或不规则换行的噪声文本

## 场景标签

 · 领域:自然语言处理/文本预处理

## 证据(README 行号)

> L7: Sentencizer is a library for segmenting text into sentences, designed to make it easier to build Retrieval Augmented
> L95: Sentence splitting is a crucial step in the preprocessing pipeline of Natural Language Processing (NLP) tasks, espe

## 星数曲线

```mermaid
xychart-beta
    title "sentencizer/sentencizer 星数(近 4 点)"
    x-axis ["2026-12-04", "2026-12-24", "2027-01-01", "2027-01-02"]
    y-axis "stars" 48 --> 51
    line [49, 50, 49, 49]
```

2026-12-04 49 → 2027-01-02 49（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `028cc1f8e077` · [字段定义](../../DATASET.md)*
