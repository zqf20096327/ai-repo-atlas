# aymara/lima

⭐ 120 · C++ · NOASSERTION · 推送 2026-12-19 · [GitHub](https://github.com/aymara/lima) · [官网](http://aymara.github.io/lima/) · 组织维护

**多语言 NLP 分析工具包：分词、词性标注、依存句法与实体抽取**

CEA LIST 开发的多语言自然语言处理 C++ 工具包，MIT 许可。提供基于 libtorch 训练的神经模块，在 CPU 上以 Eigen 运行，覆盖分词、词性标注、形态特征、词形还原与依存句法分析，支持 60 多种语言的模型；另含基于规则的 ModEx 机制，用于在无标注数据的领域抽取实体、关系和事件。以 C++ 库、命令行、HTTP 服务器和 Python 包四种形态提供，流水线可不改代码配置；无 GPU 支持，内置命名实体识别限于英语和法语。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 60 多种语言的神经模块：分词、词性标注、词形还原、依存分析，统一 CoNLL-U 输出
- ModEx 规则机制在无标注数据领域抽取实体、关系与事件
- 四种形态：C++ 库、命令行、HTTP 服务器、Python 包
- 纯 CPU 运行，无 GPU 支持

## 适用场景

- 对多语言文本批量做分词与依存句法分析
- 在无标注语料的垂直领域抽取实体、关系和事件
- 以 HTTP 服务或 Python 库嵌入自有文本处理流程

## 场景标签

 · 领域:自然语言处理/文本分析

## 证据(README 行号)

> L9: LIMA is a multilingual natural language processing analyzer developed by
> L13: - **Neural modules** (trained with libtorch, run on the CPU with Eigen) for tokenization, part-of-speech tagging an
> L31: - **Embeddable**: C++ library, command line, HTTP server and Python package;

## 星数曲线

```mermaid
xychart-beta
    title "aymara/lima 星数(近 3 点)"
    x-axis ["2026-11-20", "2026-11-26", "2026-12-19"]
    y-axis "stars" 118 --> 121
    line [119, 120, 120]
```

2026-11-20 119 → 2026-12-19 120（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `61a9063afe0f` · [字段定义](../../DATASET.md)*
