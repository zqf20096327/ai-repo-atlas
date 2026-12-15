# concilium-mcp/web-server

⭐ 38 · Python · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/concilium-mcp/web-server) · 组织维护

**自托管 AI 代理知识库：笔记、看板与代理记忆经 MCP 读写**

基于 FastAPI、PostgreSQL 与 pgvector 的自托管知识库，为团队提供嵌套文件夹、Markdown 编辑器、wikilinks/反向链接的笔记工作区，以及按项目的 Kanban 看板。每次保存笔记即分块、嵌入并索引，代理通过 MCP 或 REST API 执行混合检索（语义+全文）与带版本控制、重复检测的写入。代理注册表提供系统提示词、持久记忆、会话摘要与任务，load_agent 在新会话恢复上下文；代理的档案变更默认需人工批准。支持 Obsidian vault 导入、PDF/docx/OCR 文件导入、审计日志与三种界面语言。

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

- PostgreSQL+pgvector 上的混合检索（语义+全文），写入带版本控制与重复告警
- 代理持久记忆、会话摘要与任务，新会话通过 load_agent 恢复
- Kanban 看板支持多代理并行：卡片认领租约、worktree/分支/MR/CI 状态记录
- 可插拔嵌入（Voyage AI、OpenAI、Hugging Face 或本地模型），reindex 命令切换

## 适用场景

- 为 Claude Code 等编码代理提供项目决策、流程与历史笔记的检索
- 团队在网页工作区写文档，代理经 MCP 读写同一知识库
- 多个代理并行开发时通过看板卡片认领避免会话冲突
- 将 Obsidian vault 迁移为可被代理语义检索的知识库

## 场景标签

`Agent 记忆` `知识库管理` `RAG` · 领域:Agent 开发

## 证据(README 行号)

> L5:  The open-source, self-hosted knowledge base for AI agents.
> L23: **Concilium is a real RAG backend, not an Obsidian vault with `.md` files.** Your team writes notes in a clean web 
> L44: **🤖 Agent registry with memory**

## 星数曲线

```mermaid
xychart-beta
    title "concilium-mcp/web-server 星数(近 6 点)"
    x-axis ["2026-11-26", "2026-12-05", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15"]
    y-axis "stars" 29 --> 39
    line [30, 31, 32, 37, 38, 38]
```

2026-11-26 30 → 2026-12-15 38（+8）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `269f0dbca502` · [字段定义](../../DATASET.md)*
