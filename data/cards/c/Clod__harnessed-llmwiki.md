# Clod/harnessed-llmwiki

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-19 · [GitHub](https://github.com/Clod/harnessed-llmwiki) · [官网](https://youtu.be/8OdnzZdUU-U) · 个人维护

**本地运行的 LLM Wiki 实现，兼作 RAG 护栏与验证试验台**

以本地 Web 应用形式实现 Karpathy 的 LLM Wiki 设想：LLM 把用户文档转写为互相链接的 Markdown wiki 页面，每句带来源引用，并以 git commit 记录每次变更、可回滚；内置 agent 完成摄取、检索与维护，自带 16 项 lint 检查与自动修复。另一用途是 RAG 试验台：在自建系统之前在自己的文档上试模型、输入/输出护栏、句子验证、token 计量与 LLM-as-judge 评测。FastAPI + SQLite（FTS5、sqlite-vec），模型可为任意 OpenAI 兼容端点，支持经 Ollama/LM Studio 全本地运行；服务器无鉴权，定位单机单人使用。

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

- 文档自动转写为带句级引用的 Markdown wiki，每次变更为 git commit
- 输入/输出护栏、句子支持度验证与每答案审计页（含 OpenTelemetry span）
- 关键词/向量/混合三种检索对比，向量检索默认关闭
- 聊天、摄取、视觉模型分开配置，任意 OpenAI 兼容端点可即时切换

## 适用场景

- 把本地文档变成可问答、可追溯引用的知识库
- 正式开发 RAG 系统前，在自己的文档上试模型与护栏
- 对比不同模型在同一批问题上的回答、引用与 token 开销
- 让 Claude Desktop 等 MCP 客户端通过可选 MCP 服务器查询 wiki

## 场景标签

`模型评测` `RAG` `文档问答` · 领域:评测与运维

## 证据(README 行号)

> L28: - **An implementation of Karpathy's LLM Wiki.** An LLM turns your documents into a wiki of interlinked Markdown pag
> L54: **Prototype a RAG system before you build it.** Ingest a sample of your documents, choose a model and ask the quest

## 星数曲线

```mermaid
xychart-beta
    title "Clod/harnessed-llmwiki 星数(近 4 点)"
    x-axis ["2026-11-29", "2026-12-04", "2026-12-06", "2026-12-19"]
    y-axis "stars" 23 --> 27
    line [24, 25, 26, 26]
```

2026-11-29 24 → 2026-12-19 26（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `10981f6966d1` · [字段定义](../../DATASET.md)*
