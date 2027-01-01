# crajah/post-graph-rag

⭐ 15 · Python · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/crajah/post-graph-rag) · [官网](https://crajah.github.io/post-graph-rag/) · 个人维护

**基于 PostgreSQL+pgvector 的双时态 Graph RAG 与 Agent 记忆库**

将向量存储、知识图谱与 Agent 记忆合并到单一 PostgreSQL + pgvector 数据库中的 Python 库：提供双时态记忆（valid time/audit time）、确定性事实取代、指数衰减的信任/显著性信号、因子图信念传播与 Dawid-Skene 来源可靠性估计、贝叶斯决策层（ACT/VERIFY/ABSTAIN）等模块。附带 post-graph-rag-mcp 服务器，提供 31 个 MCP 工具与 6 个资源供 Claude Code、Cursor、Gemini CLI、Windsurf 等 IDE/Agent 使用，无需 sidecar LLM API key。要求 Python 3.11+ 与 PostgreSQL 16+，Apache 2.0 许可，附两篇 arXiv 论文与评测基准。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 双时态记忆：as_of 有效时间与 as_believed_at 审计时间全量历史保留
- 31 工具 + 6 资源的 MCP 服务器，零 sidecar LLM API key，基于本地 PostgreSQL + ONNX
- 连续时间信号（trust/salience/relevance 指数衰减）与 hub-safe 涟漪传播
- 纯 Python 因子图与阻尼 Loopy Belief Propagation（零 NumPy）

## 适用场景

- 为 AI Agent 提供可追溯、可撤销的长期记忆存储
- 在已有 PostgreSQL 基础设施上构建 Graph RAG 检索
- 通过 MCP 将项目知识库接入 Claude Code / Cursor 等 IDE
- 需要多租户隔离与来源出处审计的知识管理系统

## 场景标签

`Agent 记忆` `RAG` `知识图谱` `知识库管理` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Living, bi-temporal agent memory and Graph RAG on the PostgreSQL you already run.**
> L23: - **20-second IDE & agent memory:** `post-graph-rag-mcp` ships **31 MCP tools & 6 resources** for Claude Code, Gemi
> L25: No separate vector store. No graph engine to operate. One database, one backup, and ACID transactions that span you

## 星数曲线

```mermaid
xychart-beta
    title "crajah/post-graph-rag 星数(近 4 点)"
    x-axis ["2026-12-03", "2026-12-12", "2026-12-31", "2027-01-01"]
    y-axis "stars" 12 --> 16
    line [13, 14, 15, 15]
```

2026-12-03 13 → 2027-01-01 15（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-29 · 置信度 mid · 依据 README sha `2950e4c5ecef` · [字段定义](../../DATASET.md)*
