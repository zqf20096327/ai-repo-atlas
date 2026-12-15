# antflydb/antfly

⭐ 541 · Zig · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/antflydb/antfly) · [官网](https://antfly.io) · 组织维护

**面向搜索/RAG 开发者的内建推理搜索数据库**

Zig 编写的开源搜索与推理数据库，在同一张表上承载 BM25 全文、稠密/稀疏向量与图遍历索引；分块、嵌入、重排、转录、OCR 等模型以进程内方式运行，写入数据时自动生成向量、分块、实体与图边。支持单文件、单节点热备、多 Raft 集群与对象存储 serverless 四种部署形态，并内建带流式输出的 RAG agent 与自然语言转结构化查询的 agent。提供 CLI、可嵌入 C API 与多语言绑定、SDK、React 组件及 Postgres 扩展，另有托管版 Antfly Cloud。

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

- 混合检索：BM25、稠密（RaBitQ 压缩）与稀疏（SPLADE）向量一次查询融合
- 内建 RAG agent：流式、多轮对话、工具调用（图遍历与 Exa 网络搜索）、置信度打分
- 内建推理运行时：GGUF、safetensors、ONNX 本地推理，支持 LoRA/QLoRA/DPO 等微调配方
- 多形态部署：单 .aflite 文件、热备单节点、多 Raft 集群、serverless（开发中）

## 适用场景

- 搭建混合检索与 RAG 问答应用
- 把 PostgreSQL 表通过 CDC 镜像进搜索引擎
- 在一个向量空间中索引并检索图像、音频、视频
- 通过 psql 兼容协议或 SQL 查询搜索索引

## 场景标签

`RAG` `语义搜索` `多模态` · 领域:知识与检索

## 证据(README 行号)

> L3: Antfly is an open-source search-and-inference database written in Zig. One engine carries full-text (BM25), dense, a
> L69: - **RAG agents** — built-in retrieval-augmented generation with streaming, multi-turn chat, tool calling (graph tra
> L87: - **Bring your own models** — Ollama, OpenAI, OpenRouter, Cohere, Bedrock, Gemini, Vertex AI, or run models locally

## 星数曲线

```mermaid
xychart-beta
    title "antflydb/antfly 星数(近 18 点)"
    x-axis ["2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-10", "2026-12-13", "2026-12-14", "2026-12-15"]
    y-axis "stars" 479 --> 546
    line [484, 495, 507, 511, 517, 519, 521, 522, 526, 527, 528, 530, 534, 536, 537, 538, 541, 541]
```

2026-11-16 484 → 2026-12-15 541（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-13 · 置信度 high · 依据 README sha `33ef59cc38cf` · [字段定义](../../DATASET.md)*
