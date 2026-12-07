# xerj-org/xerj

⭐ 25,114 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/xerj-org/xerj) · [官网](https://xerj.org) · 组织维护

**给 AI agent 用的单二进制搜索引擎与 MCP 服务器**

单个 Rust 二进制的本地搜索引擎与 MCP 服务器：索引代码、文档、日志、JSONL/CSV 和 PDF，提供 BM25、向量与混合检索、基于 tree-sitter 的代码搜索，以及 /_memory 的 agent 记忆接口，对外暴露 Elasticsearch 兼容 API，可与 Claude Code、Cursor 及任意 MCP 客户端配合。引擎源码为 Apache-2.0；rc.101 起发布二进制中的 XERJ Query-1 模型 crate 为专有、训练数据未公开。主要场景为参考编码与 RAG，定位单用户开发机使用。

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

- 单 Rust 二进制：BM25 全文、向量与混合搜索，代码搜索经 tree-sitter 提取符号与行号
- Elasticsearch 兼容 API，ES-YAML 一致性 1448/1458，无 JVM
- 通过 /_memory 与 MCP 工具（xerj_facts_ask 等）提供 agent 记忆与检索
- autoindex 自动识别文件夹内容并生成类型化索引

## 适用场景

- 给编码 agent 建参考编码：索引相近开源仓库供其检索而非逐文件读
- 为 agent 接入本地代码/文档/日志的检索与 RAG
- 用 /_memory 给 agent 提供可写入的记忆存储
- 在无 JVM 环境获得 Elasticsearch 兼容的搜索接口

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L30:  An AI-native search engine in one Rust binary.
> L102: **Local-first search engine and MCP server for AI agents.** One Rust binary indexes code, docs,
> L104: memory, behind an Elasticsearch-compatible API. Works with Claude Code, Cursor and any MCP client.

## 星数曲线

```mermaid
xychart-beta
    title "xerj-org/xerj 星数(近 27 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 14232 --> 26103
    line [15221, 18584, 18771, 18856, 18965, 19034, 19071, 19115, 19155, 19203, 19239, 17991, 19080, 19239, 19411, 20257, 21505, 21639, 22281, 22529, 22739, 23021, 23315, 23543, 23736, 24199, 25114]
```

2026-11-07 15,221 → 2026-12-07 25,114（+9,893）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `862b2d7ad481` · [字段定义](../../DATASET.md)*
