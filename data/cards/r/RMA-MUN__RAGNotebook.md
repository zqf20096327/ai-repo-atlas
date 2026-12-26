# RMA-MUN/RAGNotebook

⭐ 504 · Python · NOASSERTION · 推送 2026-12-22 · [GitHub](https://github.com/RMA-MUN/RAGNotebook) · 个人维护 · 中文 README

**面向个人的笔记知识管理工具，用知识图谱与 RAG 解决知识散落问题**

基于 FastAPI + LangChain + Neo4j + React 构建的个人知识管理工具，融合笔记管理与 RAG 问答：上传文档自动构建知识图谱，检索时沿图扩展证据并附来源引用。笔记保存后 LLM 异步生成标签，支持 Neo4j 向量+全文混合检索（RRF 融合）、艾宾浩斯间隔重复回顾、AI 联机补全与续写/摘要，会话经 MySQL 持久化并按用户隔离知识库。Docker 一键启动 5 个容器；模型统一走 OpenAI 兼容协议可切换服务商。License 为 MIT + NO CLAUDE 双许可条款。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- LLM 抽取实体关系存入 Neo4j，图谱引导的 Agentic RAG 问答并附来源引用
- 多格式文档上传（txt/pdf/md/pptx/docx），Neo4j 向量+全文混合检索（RRF 融合）
- AI 写作辅助：联机补全、续写/扩写/摘要，SSE 流式输出
- 艾宾浩斯遗忘曲线间隔重复回顾与用户级知识库隔离

## 适用场景

- 把散落的笔记和文档统一存入知识图谱做检索问答
- 写笔记时用 AI 联机补全和续写辅助
- 按遗忘曲线安排笔记回顾对抗遗忘
- 求职者需要一个完整的 RAG + 知识图谱学习项目

## 场景标签

`知识库管理` `知识图谱` `RAG` `文档问答` · 领域:知识与检索

## 证据(README 行号)

> L14: AI 驱动的个人知识管理工具，融合 **笔记管理 + neo4j知识图谱 + GraphRAG + AI 写作辅助**，解决"笔记写了从不回看、知识散落成孤岛"的问题。
> L54: - **💬 智能问答**：图谱引导的 Agentic RAG 对话，回答附知识图谱与笔记来源引用
> L189: |OpenAI 兼容 API|LLM 服务（DashScope / DeepSeek / SiliconFlow / Ollama 任选）|

## 星数曲线

```mermaid
xychart-beta
    title "RMA-MUN/RAGNotebook 星数(近 8 点)"
    x-axis ["2026-11-27", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-22", "2026-12-26"]
    y-axis "stars" 495 --> 505
    line [496, 497, 499, 500, 502, 503, 504, 504]
```

2026-11-27 496 → 2026-12-26 504（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-23 · 置信度 high · 依据 README sha `0e44ed8645a7` · [字段定义](../../DATASET.md)*
