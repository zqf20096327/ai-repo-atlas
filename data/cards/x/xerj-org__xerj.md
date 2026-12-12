# xerj-org/xerj

⭐ 26,897 · Rust · Apache-2.0 · 推送 2026-12-11 · [GitHub](https://github.com/xerj-org/xerj) · [官网](https://xerj.org) · 组织维护

**面向 agent 与 bot 的本地 AI 搜索引擎与 MCP 服务器**

单个 Rust 二进制提供本地优先的搜索引擎：自动索引代码、文档、日志、JSONL/CSV 与 PDF，支持 BM25 全文、向量与混合检索、基于 tree-sitter 的代码搜索，以及经 /_memory 提供的 agent 记忆，接口与 Elasticsearch API 兼容（无 JVM）。rc.101 引入专有的 XERJ Query-1 模型：把问题编译为对已存事实的程序，输出 UNKNOWN/CONFLICT，CPU 离线运行。引擎源码 Apache-2.0，模型 crates 随发布二进制分发但闭源，源码构建不含该模型。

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

- 单二进制 BM25/向量/混合检索与代码搜索，Elasticsearch 兼容 API 无 JVM
- /_memory 与 MCP 工具对接 Claude Code、Cursor 等客户端
- autoindex 命令一键索引任意文件夹（代码/文档/日志/PDF/SQLite/CSV）
- XERJ Query-1 模型 CPU 离线运行，默认关闭，需发布版二进制与 --facts-model-dir

## 适用场景

- 给编码 agent 建参考代码库索引，检索他人解决方案再写码
- 为 agent 提供本地记忆与 RAG 检索后端
- 替代 Elasticsearch 做本地全文检索
- 对本地数据集生成离线数据地图（HTML/Markdown）

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L102: **Local-first search engine and MCP server for AI agents.** One Rust binary indexes code, docs,
> L103: logs, JSONL/CSV and PDFs for BM25 full-text, vector and hybrid search, code search and agent
> L104: memory, behind an Elasticsearch-compatible API. Works with Claude Code, Cursor and any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "xerj-org/xerj 星数(近 25 点)"
    x-axis ["2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12"]
    y-axis "stars" 17101 --> 27787
    line [19034, 19071, 19115, 19155, 19203, 19239, 17991, 19080, 19239, 19411, 20257, 21505, 21639, 22281, 22529, 22739, 23021, 23315, 23543, 23736, 24199, 25114, 25672, 26741, 26897]
```

2026-11-13 19,034 → 2026-12-12 26,897（+7,863）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `57209adeb126` · [字段定义](../../DATASET.md)*
