# datasciencecampus/classifai

⭐ 22 · Python · MIT · 推送 2026-12-21 · [GitHub](https://github.com/datasciencecampus/classifai) · [官网](https://datasciencecampus.github.io/classifai/) · 组织维护

**官方统计文本分类的语义搜索与 RAG Python 包**

英国国家统计局数据科学团队出品的 Python 包，用于将自由文本（如调查问卷回答）分类到官方统计分类体系（SIC、SOC、COICOP 等）。核心机制是在带标签的知识库上做向量相似度检索，可选地以 RAG hook 接入生成模型后处理结果；无需训练或微调，结果附带匹配条目便于解释。支持多种嵌入后端、自定义前后处理 hook，并可经 FastAPI 部署为 REST 服务。知识库以 CSV 提供，质量决定分类效果。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 基于知识库语义检索的文本分类，无需训练或微调
- 内置 FastEmbed、Google Cloud、HuggingFace、Ollama 四种向量iser，支持自定义
- 内置 FastAPI REST 接口，可直接用 uvicorn 部署
- 提供评估模块与 RAG hook 示例 notebook（DEMO 目录）

## 适用场景

- 把调查问卷自由文本自动归类到 SIC/SOC/COICOP 等统计分类
- 为编码 free text 的 Web 应用提供 REST 后端
- 在定时统计处理管线中作为 Python SDK 调用的分类环节
- 对带大量不平衡标签的分类任务做一次性分析

## 场景标签

`RAG` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: ClassifAI is a free, open-source (MIT Licence) Python package that simplifies semantic search and Retrieval Augmente
> L25: ClassifAI facilitates text classification using semantic search over a knowledgebase (possibly augmented by RAG).
> L28: **Semantic search** uses a vectoriser (usually a language model) to convert each document into a vector (called an 

## 星数曲线

```mermaid
xychart-beta
    title "datasciencecampus/classifai 星数(近 2 点)"
    x-axis ["2026-11-23", "2026-12-22"]
    y-axis "stars" 21 --> 23
    line [22, 22]
```

2026-11-23 22 → 2026-12-22 22（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `55860f29a04e` · [字段定义](../../DATASET.md)*
