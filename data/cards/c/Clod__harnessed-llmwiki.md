# Clod/harnessed-llmwiki

⭐ 27 · Python · Apache-2.0 · 推送 2026-12-22 · [GitHub](https://github.com/Clod/harnessed-llmwiki) · [官网](https://youtu.be/8OdnzZdUU-U) · 个人维护

**本地运行的 LLM Wiki 应用与 RAG 测试台**

将 Karpathy 的 LLM Wiki 构想实现为本地应用：LLM 读取用户文档生成互链的 Markdown wiki，用户在本机阅读并向 wiki 提问，回答带页级引用。同时充当 RAG 系统测试台：在自己文档样本上尝试模型、输入/输出护栏、句级验证与 token 成本，比较关键词/向量/混合三种检索。基于 FastAPI + SQLite（FTS5、sqlite-vec），支持任意 OpenAI 兼容端点，内嵌 agent，另提供可选 MCP server 供 Claude Desktop 等客户端查询。服务器无鉴权，仅限单机单人使用。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文档自动生成互链 wiki，每句带来源引用，随新增文档持续更新
- 输入/输出护栏与句级支持度验证， unanswered 句标红
- 每个回答附审计页：检索片段、替换前 LLM 文本、OpenTelemetry span
- 16 项 lint 检查自动发现矛盾/陈旧/孤儿页面并自动修复安全项

## 适用场景

- 把本地文档变成可问答、带引用的知识 wiki
- 正式开发前在自己文档上原型化并评测 RAG 方案
- 比较不同模型在相同问题上的回答、引用与 token 开销
- 让已有的 Claude Desktop/Code 等 MCP 客户端查询本地 wiki

## 场景标签

`模型评测` `RAG` `文档问答` · 领域:评测与运维

## 证据(README 行号)

> L30: - **An implementation of Karpathy's LLM Wiki.** An LLM turns your documents into a wiki of interlinked Markdown pag
> L56: **Prototype a RAG system before you build it.** Ingest a sample of your documents, choose a model and ask the quest

## 星数曲线

```mermaid
xychart-beta
    title "Clod/harnessed-llmwiki 星数(近 5 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-06", "2026-12-24", "2026-12-25"]
    y-axis "stars" 23 --> 28
    line [24, 25, 26, 27, 27]
```

2026-11-29 24 → 2026-12-25 27（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `84ef35ced0cc` · [字段定义](../../DATASET.md)*
