# DerwenAI/strwythura

⭐ 235 · Python · MIT · 推送 2026-12-30 · [GitHub](https://github.com/DerwenAI/strwythura) · [官网](https://blog.derwen.ai/strwythura-2a8007af3682?source=friends_link&sk=93eb7dcce1f48206162e1f69a0f57661) · 组织维护

**教程：从结构化与非结构化数据构建实体解析知识图谱**

以教程形式讲解如何从结构化数据源与非结构化内容构建实体解析知识图谱（ERKG），实现本体管线与面向特定领域的上下文工程。流程分四步：用 Senzing SDK 做实体解析生成图骨架，用 RDFlib/NetworkX 构建语义层，爬取并解析文档生成向量与词法图，再做 human-in-the-loop 实体定义人工校订。最终产出一个 Streamlit 应用实现增强版 GraphRAG 问答聊天机器人，并带 Opik 的 MLOps 观测。代码也打包为 Python 库，可本地或气隙环境运行，也可改配远程 LLM 服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- Senzing SDK 实体解析 + RDFlib 语义层 + NetworkX 属性图的知识图谱构建管线
- GLiNER 零样本命名实体识别与 spaCy NLP 管线解析非结构化文本
- LanceDB 向量存储、实体嵌入与 graph algorithms 支持的增强 GraphRAG 问答
- human-in-the-loop 实体校订与 Opik 观测优化

## 适用场景

- 为特定领域构建实体解析知识图谱并搭建 GraphRAG 问答机器人
- 学习实体解析、NER、本体管线等技术的动手教程
- 在气隙环境本地运行知识图谱构建流程

## 场景标签

`知识图谱` `教程课程` `聊天机器人` · 领域:对话与助手

## 证据(README 行号)

> L9: This tutorial explains how to construct an *entity resolved knowledge graph*
> L12: optimizing AI application outcomes within a specific domain.
> L92: The end result is a **Streamlit** app which implements an enhanced

## 星数曲线

```mermaid
xychart-beta
    title "DerwenAI/strwythura 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-31", "2027-01-02"]
    y-axis "stars" 233 --> 236
    line [234, 235, 235]
```

2026-12-03 234 → 2027-01-02 235（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `695fcb0cfe6b` · [字段定义](../../DATASET.md)*
