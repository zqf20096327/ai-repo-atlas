# ENDEVSOLS/LongParser

⭐ 30 · Python · NOASSERTION · 推送 2026-11-09 · [GitHub](https://github.com/ENDEVSOLS/LongParser) · [官网](https://endevsols.com/open-source/longparser) · 组织维护

**面向 RAG 流水线的隐私优先文档解析与分块引擎**

开源 Python 库，读取 PDF/DOCX/PPTX/XLSX/CSV，保留标题、表格、公式等结构，按 token 预算与标题层级切分为可用于 RAG 的 chunk。流程覆盖提取（Docling 默认，可选 PyMuPDF/Marker）、质量评分与 PII 脱敏、人工审核（HITL，基于 LangGraph interrupt 与 MongoDB checkpointer）、嵌入索引（Chroma/FAISS/Qdrant）与带三层记忆的内置聊天引擎。另提供 FastAPI 生产服务（MongoDB/Redis/ARQ）、租户隔离与 RBAC，以及 LangChain/LlamaIndex 适配器。全部处理在本地运行，数据不出本方基础设施。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五阶段流水线：提取→校验→HITL 审核→分块→嵌入索引
- PII 脱敏（Regex + spaCy NER）与零 ML 启发式质量评分
- 多 LLM 提供方（OpenAI/Gemini/Groq/OpenRouter）与多向量后端
- FastAPI 服务端含租户隔离、RBAC、限流与 docker-compose 部署

## 适用场景

- 把企业文档批量解析成可直接入向量库的 RAG chunk
- 在索引前安排人工审核与修订 chunk 内容
- 对含个人敏感信息的文档做本地脱敏处理
- 为 LangChain/LlamaIndex 项目接入文档加载器

## 场景标签

`文档解析` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L30: **LongParser** is an open-source Python library that turns complex documents into clean, structured data that AI sy
> L38: 5. **Embed and index:** store chunks in Chroma, FAISS or Qdrant, and query them through a built-in chat engine.
> L56: |**Production-ready API**|FastAPI + Motor (MongoDB) + ARQ + Redis (Queue & Rate Limiting)|

## 星数曲线

```mermaid
xychart-beta
    title "ENDEVSOLS/LongParser 星数(近 2 点)"
    x-axis ["2026-11-20", "2026-12-19"]
    y-axis "stars" 29 --> 31
    line [30, 30]
```

2026-11-20 30 → 2026-12-19 30（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `28714d85d413` · [字段定义](../../DATASET.md)*
