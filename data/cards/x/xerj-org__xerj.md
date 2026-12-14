# xerj-org/xerj

⭐ 26,994 · Rust · Apache-2.0 · 推送 2026-12-13 · [GitHub](https://github.com/xerj-org/xerj) · [官网](https://xerj.org) · 组织维护

**为 AI agent 提供本地检索、记忆与 MCP 服务的单二进制搜索引擎**

用 Rust 编写的本地优先搜索引擎与 MCP 服务器：单个二进制索引代码、文档、日志、JSONL/CSV、PDF 和 SQLite，支持 BM25 全文、向量与混合检索、代码搜索、agent 记忆（/_memory）与 RAG，API 与 Elasticsearch 兼容。核心工作流是 reference coding：agent 检索已索引的开源仓库，在写代码前复用既有解法。发布二进制内置专有的 Query-1.5 事实模型，把问题编译为对已存储事实的小程序，源码仓库不含该模型。引擎源码 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单二进制提供 BM25、向量与混合搜索，Elasticsearch 兼容 API，无需 JVM
- /_memory 命名空间与 MCP 工具，配合 Claude Code、Cursor 等客户端
- 发布二进制内置 Query-1.5 事实模型：离线 CPU 运行，无嵌入无 GPU
- autoindex 一条命令索引文件夹为类型化可查询索引

## 适用场景

- 让 coding agent 检索参考仓库以减少逐文件读取消耗的 token
- 为 agent 提供本地持久记忆与 RAG 检索后端
- 替代 Elasticsearch 在本地做全文/混合搜索
- 对代码、日志、PDF 等做安全审计与检索

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L118: **Local-first search engine and MCP server for AI agents.** One Rust binary indexes code, docs,
> L120: memory, behind an Elasticsearch-compatible API. Works with Claude Code, Cursor and any MCP client.
> L31:  An AI-native search engine in one Rust binary.

## 星数曲线

```mermaid
xychart-beta
    title "xerj-org/xerj 星数(近 25 点)"
    x-axis ["2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14"]
    y-axis "stars" 17091 --> 27894
    line [19115, 19155, 19203, 19239, 17991, 19080, 19239, 19411, 20257, 21505, 21639, 22281, 22529, 22739, 23021, 23315, 23543, 23736, 24199, 25114, 25672, 26741, 26897, 26803, 26994]
```

2026-11-15 19,115 → 2026-12-14 26,994（+7,879）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-14 · 置信度 mid · 依据 README sha `bfcdd15ff00b` · [字段定义](../../DATASET.md)*
