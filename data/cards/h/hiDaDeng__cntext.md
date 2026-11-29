# hiDaDeng/cntext

⭐ 473 · Python · MIT · 推送 2026-11-28 · [GitHub](https://github.com/hiDaDeng/cntext) · [官网](https://textdata.cn/) · 个人维护 · 中文 README

**面向计算社会科学研究者的中文文本分析 Python 库**

cntext 是为处理文本数据的计算社会科学研究者提供的 Python 包，支持文件读取、词典分析、词频统计、可读性、相似度、词向量训练、语义投影及 LLM 辅助结构化文本分析。内置中英文 YAML 词典（HowNet、DUTIR、NRC、Loughran-McDonald 等），可从 txt/pdf/docx/csv 等文件构建研究数据集，并重点提供 WEPA（词嵌入投影法）的可复现工作流，配套论文演示与测试文件。通过 pip 安装，支持 Python 3.9–3.12。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WEPA 语义投影测量工作流，一行调用完成打分，配套可复现演示文件
- 内置 15+ 中英德 YAML 词典资源，覆盖情感、金融、不确定性等类别
- 支持训练 Word2Vec/GloVe/FastText 模型与种子词典扩展
- llm 模块支持以 LLM 做分类、抽取、摘要等结构化文本分析

## 适用场景

- 从中文年报提取 MD&A 段落并构建企业层面文本指标
- 基于词典或词向量对文本做情感与语义类别打分
- 用 WEPA 方法从社交媒体文本测量心理构念
- 复现论文中的语义投影测量流程

## 场景标签

`科研工具` · 领域:学习与行业

## 证据(README 行号)

> L7: **cntext** is a Python package for computational social science researchers who work with text data. It supports fil
> L41: WEPA is a **theory-driven semantic projection workflow** for measuring construct-related linguistic salience in use

## 星数曲线

```mermaid
xychart-beta
    title "hiDaDeng/cntext 星数(近 9 点)"
    x-axis ["2026-10-27", "2026-10-30", "2026-10-31", "2026-11-06", "2026-11-08", "2026-11-10", "2026-11-21", "2026-11-26", "2026-11-29"]
    y-axis "stars" 467 --> 474
    line [468, 469, 470, 468, 472, 473, 472, 473, 473]
```

2026-10-27 468 → 2026-11-29 473（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `aa1a7a0b2ec3` · [字段定义](../../DATASET.md)*
