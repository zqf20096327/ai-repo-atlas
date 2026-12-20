# fstamatelopoulos/cerefox

⭐ 20 · TypeScript · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/fstamatelopoulos/cerefox) · [官网](https://cerefox.org/) · 个人维护

**为多个 AI agent 提供可共享读写与检索的持久记忆库**

Cerefox 是一个用户自有的共享知识记忆层，基于 Postgres + pgvector 构建，供 Claude、ChatGPT、Cursor 等多个 AI 工具读写与检索，避免上下文在每个会话中重复。核心机制包括全文+语义混合搜索、按标题分块、元数据过滤、乐观锁并发更新、SHA-256 去重、审计日志、版本管理与可选人工审核流程。提供 MCP（本地 stdio 与 Supabase Edge Function 远程端点）、CLI、HTTP API 与 Web UI 四类访问路径。限制：仅支持 Markdown/TXT/DOCX 摄入，PDF 需上游转换；嵌入依赖 OpenAI API 或本地 ONNX 模型。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合搜索：Postgres ts_rank_cd 全文 + 向量语义搜索，可配置权重
- 多访问路径：MCP（本地/远程）、CLI、HTTP API、Web UI
- 乐观锁与软删除/恢复，审计日志记录作者类型（user/agent）
- 两种部署：自有 Supabase 项目或单容器 Docker 自托管

## 适用场景

- 让多个 AI 编码助手共享项目知识与决策记录
- 在自托管 NAS 上维护私有知识库供 agent 检索
- 跨会话、跨机器持久化 agent 产出并追踪修改来源

## 场景标签

`RAG` `语义搜索` `知识库管理` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L15: Cerefox is a **user-owned knowledge memory layer**: a persistent, curated knowledge base that sits between you and 
> L28: - **Any agent, anywhere**: local MCP (Claude Code, Codex, Cursor, Gemini, Claude Desktop); remote MCP via Supabase 
> L45: |**Hybrid search**|Combines full-text (Postgres `ts_rank_cd`) + semantic (vector) search with a configurable alpha 

## 星数曲线

```mermaid
xychart-beta
    title "fstamatelopoulos/cerefox 星数(近 2 点)"
    x-axis ["2026-11-21", "2026-12-20"]
    y-axis "stars" 19 --> 21
    line [20, 20]
```

2026-11-21 20 → 2026-12-20 20（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 mid · 依据 README sha `4527fc0abb01` · [字段定义](../../DATASET.md)*
