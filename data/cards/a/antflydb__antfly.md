# antflydb/antfly

⭐ 542 · Zig · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/antflydb/antfly) · [官网](https://antfly.io) · 组织维护

**内置搜索与推理引擎的开源数据库：全文/向量/图检索一体化**

用 Zig 编写的搜索与推理数据库，同一张表上承载 BM25 全文、稠密与稀疏向量索引及图遍历；写入数据时自动生成嵌入、分块、实体与图边。分块、嵌入、重排、转录、OCR 等模型在进程内运行，内置带流式输出、工具调用与置信度评分的 RAG Agent 与自然语言转查询的 Agent。部署形态包括单文件 `.aflite`、单节点热备、multi-Raft 集群与（开发中的）对象存储 serverless；提供 CLI、C API 嵌入库及 Go/Python/Rust/TypeScript 绑定，并附 PostgreSQL 扩展与 React 搜索组件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一查询内融合 BM25、稠密（RaBitQ/SPFresh）与稀疏（SPLADE）向量检索
- 进程内推理运行时：嵌入、重排（ColBERT/ColQwen2）、OCR、转录、生成
- 内置 RAG Agent（流式、多轮、工具调用、Exa 网络搜索）与查询构建 Agent
- multi-Raft 分布式架构，含 TLA+ 形式化规约与 Jepsen 风格混沌测试

## 适用场景

- 搭建混合检索与 RAG 问答应用
- 将 PostgreSQL 表通过 CDC 镜像进搜索引擎
- 多模态图像/音频/视频向量检索
- 为 agent 提供带证据的时间性记忆与检索后端

## 场景标签

`RAG` `语义搜索` `向量数据库` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L3: Antfly is an open-source search-and-inference database written in Zig. One engine carries full-text (BM25), dense, a
> L70: - **RAG agents** — built-in retrieval-augmented generation with streaming, multi-turn chat, tool calling (graph tra
> L88: - **Bring your own models** — Ollama, OpenAI, OpenRouter, Cohere, Bedrock, Gemini, Vertex AI, or run models locally

## 星数曲线

```mermaid
xychart-beta
    title "antflydb/antfly 星数(近 15 点)"
    x-axis ["2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-19", "2026-12-20"]
    y-axis "stars" 515 --> 544
    line [517, 519, 521, 522, 526, 527, 528, 530, 534, 536, 537, 538, 541, 542, 542]
```

2026-11-21 517 → 2026-12-20 542（+25）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `fa9eb35ca482` · [字段定义](../../DATASET.md)*
