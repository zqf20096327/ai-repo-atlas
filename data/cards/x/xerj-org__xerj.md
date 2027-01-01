# xerj-org/xerj

⭐ 28,091 · Rust · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/xerj-org/xerj) · [官网](https://xerj.org) · 组织维护

**面向 agent 的本地搜索引擎与 MCP 服务器，单二进制提供检索、记忆与 RAG**

以单个 Rust 静态二进制分发的本地优先搜索引擎与 MCP 服务器：自动索引文件夹中的代码（36 种语言的 tree-sitter）、文档、日志、JSONL/CSV 与 PDF，提供 BM25、HNSW 向量与混合搜索及内置离线嵌入器（all-MiniLM-L6-v2），并带每 agent 记忆接口 /_memory 与 Elasticsearch 兼容 API。面向使用 Claude Code、Cursor 等 MCP 客户端的开发 agent，主要用途为参考编码、agent 记忆与本地 RAG。附带 Query-1/1.5 事实模型，仅存在于发布的二进制中，源码不含该部分。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单 Rust 静态二进制，零 Docker 零 JVM，覆盖 Linux/macOS/Windows
- BM25 全文、向量与混合搜索及 36 语言代码索引
- 每 agent 记忆（/_memory）与 MCP 服务器，适配 Claude Code/Cursor
- Elasticsearch 兼容 API 并通过 ES-YAML 一致性测试

## 适用场景

- 为编码 agent 索引开源仓库做参考编码，减少读文件和输出 token
- 给 agent 添加本地记忆与检索（MCP 接入）
- 本地/内网部署 RAG 与日志分析
- 作为 Elasticsearch 的兼容替代部署搜索服务

## 场景标签

`Agent 记忆` `RAG` `语义搜索` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L35: A new way for AI to search for data. XERJ is a local-first search engine and MCP server for AI agents (https://xerj
> L128: **Local-first search engine and MCP server for AI agents.** One Rust binary indexes code, docs,
> L130: memory, behind an Elasticsearch-compatible API. Works with Claude Code, Cursor and any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "xerj-org/xerj 星数(近 27 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 22514 --> 28598
    line [23021, 23315, 23543, 23736, 24199, 25114, 25672, 26741, 26897, 26803, 26994, 27194, 27275, 27398, 27601, 27752, 27583, 27884, 28021, 28031, 28041, 27994, 27998, 28011, 28030, 28079, 28091]
```

2026-12-02 23,021 → 2027-01-01 28,091（+5,070）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `6f5df22ce14e` · [字段定义](../../DATASET.md)*
