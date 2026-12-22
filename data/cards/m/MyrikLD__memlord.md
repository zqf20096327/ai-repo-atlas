# MyrikLD/memlord

⭐ 33 · Python · AGPL-3.0 · 推送 2026-11-23 · [GitHub](https://github.com/MyrikLD/memlord) · 个人维护

**自托管 MCP 记忆服务器：为个人与团队持久化 LLM 记忆**

基于 FastMCP 的自托管记忆服务器，通过 MCP 协议向客户端 LLM 提供 11 个工具（存储、检索、按标签搜索、更新、删除等）。检索采用 BM25 全文与 pgvector 向量 KNN 并行执行、经 Reciprocal Rank Fusion 融合；嵌入用内置本地 ONNX 模型，无需外部 API。支持多用户隔离、共享工作区、OAuth 2.1 授权、Web UI 管理与 JSON 导入导出，保存前自动去重，存储依赖 PostgreSQL ≥15 与 pgvector。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `dual` | AGPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 11 个 MCP 工具覆盖记忆的存取、搜索与工作区管理
- BM25 + pgvector 向量 KNN 双路检索，RRF 融合排序
- 本地 ONNX 嵌入模型随服务附带，零外部 API 配置
- OAuth 2.1 进程内授权服务器与多用户工作区隔离

## 适用场景

- 为 Claude Code 等 MCP 客户端接入持久化长期记忆
- 团队共享知识库：成员各自私有记忆加工作区共享
- 本地自托管管理 LLM 对话记忆，浏览器端 CRUD 与导出

## 场景标签

`Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L4:  Self-hosted MCP memory server for personal use and teams
> L24: - 🛠️ **11 MCP tools** — store, retrieve, recall, list, search by tag, get, update, delete, move, list workspaces, d
> L28: - 🐘 **PostgreSQL** — pgvector for embeddings, tsvector for full-text search

## 星数曲线

```mermaid
xychart-beta
    title "MyrikLD/memlord 星数(近 4 点)"
    x-axis ["2026-11-23", "2026-12-12", "2026-12-16", "2026-12-22"]
    y-axis "stars" 29 --> 34
    line [30, 32, 33, 33]
```

2026-11-23 30 → 2026-12-22 33（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `5fe5104cb11f` · [字段定义](../../DATASET.md)*
