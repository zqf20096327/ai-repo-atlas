# yzsind/wodenbase

⭐ 563 · Rust · NOASSERTION · 推送 2026-12-26 · [GitHub](https://github.com/yzsind/wodenbase) · 个人维护 · 中文 README

**兼容 MySQL 的 HTAP 数据库，为 AI agent 提供原生检索**

Rust 编写的 MySQL 兼容数据库：在同一引擎上运行事务、分析与向量/图检索，支持 MySQL classic protocol 与常见 SQL 使多数应用无需改代码迁移，并加入 RETURNING、序列、部分索引等 PostgreSQL 风格特性。面向 AI agent 提供 AI_GENERATE/AI_EMBED 等 SQL 内模型调用（Ollama、OpenAI 兼容、DashScope、vLLM 等适配器）、属性图存储与 GraphRAG、MCP Server 及 REST SQL API。提供多平台二进制包、Docker 镜像、systemd/Windows 服务安装器与源码构建路径；模型推理在库外运行。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- MySQL classic protocol 兼容，应用可保留驱动与查询迁移
- SQL 内模型调用：AI_GENERATE 文本生成与 AI_EMBED 原生嵌入，支持批处理
- 原生向量与属性图存储，向量/图/关键词混合检索共享一个 SQL 事务
- MCP Server 提供库表发现、schema 检查、SQL 执行等工具

## 适用场景

- 为 AI agent 提供事务数据与向量/图检索的统一存储
- 将现有 MySQL 应用零改码迁移并叠加分析能力
- 在 SQL 中直接生成嵌入并做 RAG/GraphRAG 检索

## 场景标签

`知识图谱` `RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: Run transactions, analytics and AI retrieval on the same business data.
> L227: write embeddings, store entity relationships, then join retrieval results back
> L233: ### Model calls in SQL: generate text and embeddings

## 星数曲线

```mermaid
xychart-beta
    title "yzsind/wodenbase 星数(近 15 点)"
    x-axis ["2026-12-10", "2026-12-12", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 243 --> 592
    line [272, 274, 276, 405, 421, 461, 494, 495, 497, 521, 533, 544, 553, 560, 563]
```

2026-12-10 272 → 2026-12-27 563（+291）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `4577c3c953d8` · [字段定义](../../DATASET.md)*
