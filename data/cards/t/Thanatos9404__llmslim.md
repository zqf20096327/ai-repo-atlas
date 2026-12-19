# Thanatos9404/llmslim

⭐ 27 · Python · MIT · 推送 2026-12-17 · [GitHub](https://github.com/Thanatos9404/llmslim) · [官网](https://www.llmslim.app) · 个人维护

**给 AI 代理提供免 LLM 调用长期记忆与上下文压缩的 MCP 服务器/库**

LLMSlim 逐字存储用户与代理消息到 SQLite/Postgres/MongoDB，检索时以确定性排序在指定 token 预算内返回回答问题的片段，全程不做 LLM 调用、不需 API key；另提供 compress 与 plan_context 在本地将提示、历史、RAG 文档与工具 schema 压缩进预算。以 Python 库、MCP 服务器与 HTTP 服务器形式运行，支持 Claude Code、Codex、Gemini CLI 等客户端接入；托管版 Orbit 与自托管版 Vault 为独立专有产品，不含在本仓库。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 五个 MCP 工具：remember/recall/list_memories/forget/fit_context
- 存储与召回均为纯代码，无模型、无嵌入 API、无网络调用
- fit_context 将长日志/文档压缩至 token 预算，默认抽取式输出确定
- 提供 Python 库、MCP 服务器与 HTTP 服务器三种运行形式

## 适用场景

- 给编码代理（Claude Code/Codex 等）加跨会话长期记忆
- 在 token 预算内压缩提示、聊天历史与 RAG 文档
- 需要可复现、可测试的记忆检索的 LLM 应用
- 敏感上下文留在本地、仅发送计划后上下文到模型

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L5: LLMSlim stores what users and agents say word for word, then returns the parts that answer a question within a
> L87: - **Makes no LLM call.** By default, storing and recalling are plain code: no model, no embedding API, no API key.
> L141: *This repository is **LLMSlim Core** (v1.0.0, MIT): local-first context planning and compression that fits prompts

## 星数曲线

```mermaid
xychart-beta
    title "Thanatos9404/llmslim 星数(近 5 点)"
    x-axis ["2026-11-20", "2026-11-21", "2026-11-26", "2026-11-29", "2026-12-19"]
    y-axis "stars" 25 --> 28
    line [26, 27, 26, 27, 27]
```

2026-11-20 26 → 2026-12-19 27（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 mid · 依据 README sha `c22c688a5eef` · [字段定义](../../DATASET.md)*
