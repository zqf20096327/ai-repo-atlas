# xerj-org/xerj

⭐ 26,803 · Rust · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/xerj-org/xerj) · [官网](https://xerj.org) · 组织维护

**给 AI agent 用的本地搜索引擎与 MCP 服务器：单二进制索引检索**

单二进制 Rust 实现的本地搜索引擎与 MCP 服务器：索引代码、文档、日志、JSONL/CSV、PDF 与 SQLite，提供 BM25 全文、向量与混合检索、代码搜索、/_memory agent 记忆与 RAG，对外暴露 Elasticsearch 兼容 API，可通过 xerj init 接入 Claude Code、Cursor 及任意 MCP 客户端。主打的 reference coding 流程让 agent 检索已索引的开源仓库片段而非逐文件读取；另有 XERJ Query 系列 facts 模型（专有、仅随发布二进制分发），可将问题编译为对已存事实的程序并输出 UNKNOWN/CONFLICT。引擎源码 Apache-2.0，模型训练数据未公开。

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

- 单 Rust 二进制提供 BM25/向量/混合搜索、代码搜索与 agent 记忆
- Elasticsearch 兼容 API，无 JVM 依赖；/_memory 命名空间与 MCP 工具
- autoindex 自动索引任意文件夹，面向 reference coding 减少 agent 输出 token
- XERJ Query-1/1.5 facts 模型离线运行于 CPU，无嵌入、无 GPU

## 适用场景

- 让编码 agent 通过检索已索引仓库复用解法，替代逐文件 grep
- 为 Claude Code/Cursor 等 MCP 客户端接入本地代码与文档检索
- 作为 Elasticsearch 兼容的本地检索后端替代方案
- 为 agent 提供持久记忆命名空间与 RAG 数据源

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L117: **Local-first search engine and MCP server for AI agents.** One Rust binary indexes code, docs,
> L33:  Why XERJ, built for agents: search, memory and a familiar API in one Rust binary. Reference coding: 2.7 times fewe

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
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 mid · 依据 README sha `cc2dc32e1760` · [字段定义](../../DATASET.md)*
