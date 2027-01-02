# xerj-org/xerj

⭐ 27,857 · Rust · Apache-2.0 · 推送 2027-01-01 · [GitHub](https://github.com/xerj-org/xerj) · [官网](https://xerj.org) · 组织维护

**给 AI agent 用的本地搜索引擎与 MCP 服务器**

单个 Rust 二进制的本地优先搜索引擎与 MCP 服务器，索引代码、文档、日志、JSONL/CSV 与 PDF，支持 BM25 全文、向量与混合搜索、代码搜索、agent 记忆（/_memory）与本地 RAG。提供 Elasticsearch 兼容 API，通过 xerj init 一条命令接入 Claude Code、Cursor 等 MCP 客户端；Corpus Hub 提供离线参考语料包。Apache-2.0 许可，无需云注册或外部 API key。内置 Query-1/1.5 事实问答模型随 release 二进制分发，源码仓库不含该模型。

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

- 单 Rust 二进制：BM25、向量与混合搜索、代码搜索、agent 记忆
- Elasticsearch 兼容 API，1574 项 ES-YAML 一致性测试通过
- xerj init 一条命令接入 Claude Code/Cursor（MCP + skill）
- 内置离线 embedder（all-MiniLM-L6-v2）与可选 Query-1.5 本地问答模型

## 适用场景

- 让 coding agent 用搜索替代逐文件读代码以减少 token 消耗
- 作为 Elasticsearch 的本地替代做全文/混合检索
- 为 agent 添加本地持久记忆与本地 RAG 知识库
- 在本地日志与 JSONL/CSV 数据上做检索分析

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L37: A new way for AI to search for data. XERJ is a local-first search engine and MCP server for AI agents (https://xerj
> L40: 2. **Use cases (https://xerj.org/use-cases):** Local MCP search for 16 coding-agent harnesses with native grep-rewr
> L130: **Local-first search engine and MCP server for AI agents.** One Rust binary indexes code, docs,
> L157: xerj init                                        # wire XERJ into Claude Code/Cursor (MCP + skill), one command

## 星数曲线

```mermaid
xychart-beta
    title "xerj-org/xerj 星数(近 27 点)"
    x-axis ["2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27", "2026-12-28", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 22838 --> 28568
    line [23315, 23543, 23736, 24199, 25114, 25672, 26741, 26897, 26803, 26994, 27194, 27275, 27398, 27601, 27752, 27583, 27884, 28021, 28031, 28041, 27994, 27998, 28011, 28030, 28079, 28091, 28091]
```

2026-12-03 23,315 → 2027-01-02 28,091（+4,776）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 mid · 依据 README sha `10fe099817c7` · [字段定义](../../DATASET.md)*
