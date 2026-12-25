# Halfofthesky/reading-protocolized

⭐ 4 · Python · NOASSERTION · 推送 2026-12-11 · [GitHub](https://github.com/Halfofthesky/reading-protocolized) · 个人维护

**让研究者在对话中对文本做可溯源 CDA/隐喻/叙事分析**

一组以 Markdown 编写的 LLM agent 技能，提供三种文本分析方法：批判话语分析（CDA，6 个模块）、叙事分析（4 个模块）与概念隐喻分析（CMA）。分析以对话形式进行，产出带引文与句号的编码表格报告，每条结论可回溯到原文，并以 CHECK BY HAND 列出需人工复核之处。面向媒体研究、文学、社会学、政治语言学等领域研究者。以 .zip/.skill 发布，支持 Claude、Codex、Gemini 等平台的技能安装机制，仅支持英语与俄语文本，许可证为 CC BY-NC 4.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 三种方法共 11 个编码模块，各模块注明理论来源（van Leeuwen、Genette、Lakoff 等）
- 报告附编码表，每条编码对应原文引文与句号，可逐条核查
- 提供 7 种方法组合的技能版本，按单一或组合方法分发
- 支持长文本的部分编码选择与 quick/research 两档分析深度

## 适用场景

- 对新闻、演讲或官方文件做批判话语分析并核查每条编码
- 分析小说中的言语/思想呈现与叙事时间结构
- 提取政治或经济文本中的概念隐喻及其评价倾向
- 对访谈与回忆录做个人叙事结构分析

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L11: *Reading, protocolized* is a set of skills that let you analyse a text with an LLM by any of three methods: critica
> L15: The skills are meant for researchers who need to describe a text, or a group of texts, systematically, matching eac
> L33: **The simplest way:** drag the `.zip` into a chat window with Claude, GPT, Gemini or another model and type: 'Insta

## 星数曲线

```mermaid
xychart-beta
    title "Halfofthesky/reading-protocolized 星数(近 3 点)"
    x-axis ["2026-12-16", "2026-12-18", "2026-12-25"]
    y-axis "stars" 2 --> 5
    line [3, 4, 4]
```

2026-12-16 3 → 2026-12-25 4（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 mid · 依据 README sha `78c99d2beaf9` · [字段定义](../../DATASET.md)*
