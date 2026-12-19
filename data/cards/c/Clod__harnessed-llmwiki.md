# Clod/harnessed-llmwiki

⭐ 26 · Python · Apache-2.0 · 推送 2026-12-18 · [GitHub](https://github.com/Clod/harnessed-llmwiki) · [官网](https://youtu.be/8OdnzZdUU-U) · 个人维护

**本地优先的个人 LLM wiki：把文档整理成可阅读、可对话、带引证的知识库**

在本机运行的个人 wiki 应用：摄取用户文档后由 LLM 生成互链的 Markdown wiki 页面，并支持围绕知识库聊天，每条回答附引用页与审计入口。基于 FastAPI、HTMX、SQLite/FTS5 与 pydantic-graph 构建，聊天分 Pre-retrieval、Agent with evidence check、No verification 三种模式，输出侧有句子与数字的证据校验；wiki 的每次变更记录为历史点，可回滚到先前状态。支持任意 OpenAI 兼容端点（本地或托管），搭配 Ollama 或 LM Studio 可全程本地运行。限制：摄取单次完成、关键词检索而非嵌入、不联网搜索。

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

- 三种问答模式：预检索、带证据校验的 Agent、无校验流式输出
- 每条回答可一键审计：流程路径、注入的段落、代码替换前的模型原文
- 16 项 lint 检查与自动修复，wiki 变更历史可整体回滚（含搜索索引）
- 兼作 RAG 测试台：护栏为具名工作流节点，支持模型切换对比与 LLM-as-judge 评测

## 适用场景

- 把自己的文档整理成可阅读、可追问的个人知识库
- 在开发 RAG 系统前用样例文档快速验证护栏与模型选择
- 需要数据不出本机的本地化文档问答场景
- 对比不同模型在同一问题集上的回答、审计与 token 消耗

## 场景标签

`知识库管理` `文档问答` `RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L14: A personal, local-first wiki that ingests your documents, builds a structured knowledge base, and lets you read and
> L48: You give the application your documents. A large language model (LLM) reads each document and writes a wiki: a set 
> L74: |**Model evaluation**|**Switching models is a setting, not a code change**: the Settings tab sets the chat, ingesti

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
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fdd22a21ff82` · [字段定义](../../DATASET.md)*
