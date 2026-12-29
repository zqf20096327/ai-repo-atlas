# RMANOV/sqlite-memory-mcp

⭐ 20 · Python · MIT · 推送 2026-12-26 · [GitHub](https://github.com/RMANOV/sqlite-memory-mcp) · 个人维护

**给 Claude Code 等编码代理的本地 SQLite 知识图谱记忆服务器**

以单个本地 SQLite 文件（WAL 并发）为存储的 MCP 记忆服务器，面向多个并发编码代理会话：FTS5 BM25 关键词检索可与可选的 sqlite-vec 语义检索经 RRF 融合；记忆写入携带来源（provenance），规范化晋升需操作员一次性审批。核心 9 个工具与官方 @modelcontextprotocol/server-memory 兼容，伴随 FastMCP 微服务器提供会话、任务、跨机桥接同步等工具，另附 PyQt6 托盘应用。商业扩展仅公开契约，定价不公开。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- WAL 模式支持 10+ 并发会话，零配置、无服务器进程、无 API key
- BM25/FTS5 与可选 sqlite-vec 语义检索经 Reciprocal Rank Fusion 融合
- provenance 记录与需操作员一次性审批的规范化晋升工作流
- 核心 9 工具与 @modelcontextprotocol/server-memory 兼容，可迁移 JSONL 记忆

## 适用场景

- 为多个并发运行的 Claude Code 会话提供共享持久记忆
- 在可信设备间经私有 GitHub 仓库同步代理记忆与任务
- 需要人工审批的记忆整理与审计追溯流程

## 场景标签

`知识图谱` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L9: - **Cross-agent MCP memory with bridge sync** — one local SQLite knowledge graph any MCP client can read and write, 
> L13: It is a production-quality, local-first MCP memory stack: a shared SQLite database under WAL concurrency (10+ sessi

## 星数曲线

```mermaid
xychart-beta
    title "RMANOV/sqlite-memory-mcp 星数(近 4 点)"
    x-axis ["2026-11-30", "2026-12-15", "2026-12-28", "2026-12-29"]
    y-axis "stars" 17 --> 21
    line [18, 19, 20, 20]
```

2026-11-30 18 → 2026-12-29 20（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `216f3aa67b47` · [字段定义](../../DATASET.md)*
