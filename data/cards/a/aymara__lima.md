# aymara/lima

⭐ 120 · C++ · NOASSERTION · 推送 2026-12-04 · [GitHub](https://github.com/aymara/lima) · [官网](http://aymara.github.io/lima/) · 组织维护

**面向开发者的多语言 NLP 分析 C++ 工具包**

CEA LIST 开发的多语言自然语言处理分析器，MIT 许可开源。核心由 libtorch 训练的神经模块构成（CPU 上经 Eigen 运行），提供分词、词性标注、形态特征、词形还原与依存句法分析，覆盖 60 多种语言，统一输出 CoNLL-U 格式；对无标注数据领域提供基于规则的 ModEx 机制抽取实体、关系和事件。提供 C++ 库、命令行、HTTP 服务器与 Python 包四种形态，管道可不改代码配置；命名实体识别仅支持英语和法语。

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

- 60 多种语言的分词/词性标注/依存分析管道，统一 CoNLL-U 输出
- ModEx 规则机制在无标注数据领域抽取实体、关系与事件
- C++ 库、命令行、HTTP 服务器、Python 包四种使用形态
- 纯 CPU 运行，无 GPU 支持

## 适用场景

- 对多语言文本做依存句法分析和词形还原
- 在缺乏标注数据的领域配置规则抽取实体与事件
- 通过 HTTP 服务或 Python 包在应用中嵌入 NLP 分析

## 场景标签

 · 领域:自然语言处理/深度学习

## 证据(README 行号)

> L9: LIMA is a multilingual natural language processing analyzer developed by
> L13: - **Neural modules** (trained with libtorch, run on the CPU with Eigen) for tokenization, part-of-speech tagging an
> L31: - **Embeddable**: C++ library, command line, HTTP server and Python package;

## 星数曲线

```mermaid
xychart-beta
    title "aymara/lima 星数(近 3 点)"
    x-axis ["2026-11-02", "2026-11-26", "2026-12-05"]
    y-axis "stars" 118 --> 121
    line [119, 120, 120]
```

2026-11-02 119 → 2026-12-05 120（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `55654e83a508` · [字段定义](../../DATASET.md)*
