# concilium-mcp/web-server

⭐ 39 · Python · Apache-2.0 · 推送 2026-12-15 · [GitHub](https://github.com/concilium-mcp/web-server) · 组织维护

**自托管知识库：供 Claude 等 AI agent 经 MCP 读写团队笔记与记忆**

基于 FastAPI 与 PostgreSQL+pgvector 的自托管知识库，提供团队笔记工作区（嵌套文件夹、Markdown 编辑器、wikilinks/反链）、Kanban 看板与 agent 注册表。保存时笔记被分块、嵌入并索引，支持混合检索（语义+全文）、文档版本化与插入前重复检测。任何经 MCP 或 REST API 接入的 agent 可查询、写入该知识库；agent 具备系统提示词档案、持久记忆、会话摘要与任务，新会话可通过 load_agent 恢复上下文。Profile 变更需人工审批。安装走 Docker 一键脚本或源码（Python 3.11+、uv）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | locked-api |  |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 经 MCP 与 REST API 供 agent 查询、插入、更新知识，内置版本化与重复检测
- PostgreSQL+pgvector 上的混合检索（语义+全文），token 精简的检索返回
- agent 注册表：档案、持久记忆、会话摘要、任务与人工审批治理
- 可插拔嵌入：Voyage AI、OpenAI、Hugging Face (bge-m3) 或本地模型，可 reindex 切换

## 适用场景

- 给团队建一个 Claude 等 agent 可检索可写入的共享知识库
- 为 agent 提供跨会话延续的持久记忆与任务
- 导入 Obsidian vault 或 PDF/Word 文档并自动嵌入
- 自托管场景下用本地嵌入模型省去 API 费用

## 场景标签

`知识库管理` `Agent 记忆` `RAG` `提示工程` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The open-source, self-hosted knowledge base for AI agents.
> L23: **Concilium is a real RAG backend, not an Obsidian vault with `.md` files.** Your team writes notes in a clean web 
> L44: **🤖 Agent registry with memory**

## 星数曲线

```mermaid
xychart-beta
    title "concilium-mcp/web-server 星数(近 7 点)"
    x-axis ["2026-12-03", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2027-01-01", "2027-01-02"]
    y-axis "stars" 29 --> 40
    line [30, 31, 32, 37, 38, 39, 39]
```

2026-12-03 30 → 2027-01-02 39（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `577b46a1db87` · [字段定义](../../DATASET.md)*
