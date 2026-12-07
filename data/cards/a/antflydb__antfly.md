# antflydb/antfly

⭐ 536 · Zig · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/antflydb/antfly) · [官网](https://antfly.io) · 组织维护

**面向开发者的搜索与推理一体开源数据库**

用 Zig 编写的开源搜索与推理数据库：同一张表上承载 BM25 全文、稠密/稀疏向量索引与图遍历，分块、嵌入、重排、转录、OCR 等模型在进程内运行，写入数据时自动生成嵌入、分块、实体与图边，并内置 RAG agent。部署形态覆盖单文件 .aflite、单节点热备、multi-Raft 集群与对象存储上的 serverless（进行中）。提供 CLI、C API 嵌入库、多语言 SDK、Postgres 扩展、React 组件与 Web 控制台 Antfarm；协议采用 TLA+ 规约与 Jepsen 风格混沌测试。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 同一引擎内置混合检索：BM25、稠密/稀疏向量（SPLADE、RaBitQ）与融合排序
- 进程内推理运行时：嵌入、重排（ColBERT/ColQwen2）、OCR、转录、生成
- 内置 RAG agent 与查询构建 agent，支持流式多轮对话与工具调用
- multi-Raft 分布式架构，含 ACID 事务、分片与 PostgreSQL CDC 同步

## 适用场景

- 为应用搭建混合检索与 RAG 问答服务
- 把 PostgreSQL 表通过 CDC 镜像进搜索引擎
- 用图索引做数据关系抽取与知识图谱查询
- 在单文件嵌入式模式下离线运行检索与推理

## 场景标签

`RAG` `语义搜索` `知识图谱` · 领域:知识与检索

## 证据(README 行号)

> L3: Antfly is an open-source search-and-inference database written in Zig. One engine carries full-text (BM25), dense, a
> L87: - **Bring your own models** — Ollama, OpenAI, OpenRouter, Cohere, Bedrock, Gemini, Vertex AI, or run models locally
> L92: - **MCP and A2A protocols** — protocol adapters let agents and LLMs use Antfly directly, and an n8n guide wires it 

## 星数曲线

```mermaid
xychart-beta
    title "antflydb/antfly 星数(近 19 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-05", "2026-12-07"]
    y-axis "stars" 465 --> 542
    line [471, 480, 482, 483, 484, 495, 507, 511, 517, 519, 521, 522, 526, 527, 528, 530, 534, 536, 536]
```

2026-11-07 471 → 2026-12-07 536（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 mid · 依据 README sha `f1ee03ae4d7e` · [字段定义](../../DATASET.md)*
