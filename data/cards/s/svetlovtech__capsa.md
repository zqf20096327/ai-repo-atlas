# svetlovtech/capsa

⭐ 49 · Go · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/svetlovtech/capsa) · [官网](https://svetlovtech.github.io/capsa/) · 个人维护

**自托管 AI agent 记忆与知识库：PostgreSQL 存储，经 MCP 提供语义与词检索**

面向个人或小团队的自托管知识存储，以 OKF Markdown 概念形式存于单一 PostgreSQL 实例（含 pgvector），通过 MCP（Streamable HTTP 或 stdio）供 agent 检索与写入。检索仅含一次 embeddings 调用与 BM25 词检索，无模型参与读写；文件按原样存储，读取文本由指定 reader 完成，OCR 交给操作者。提供 63 规则 linter、写审计 feed、结果字节预算、skills 目录（setup/resume/checkpoint/curate）及导入导出（Obsidian vault 作为目录导入，byte-for-byte 导出）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义检索（embeddings）与 BM25 词检索，检索环节无模型参与
- OKF Markdown bundle 导入导出，文件 byte-for-byte 还原，Obsidian vault 可导入
- 经 MCP 服务的 agent 记忆：概念读取、版本检查写入、审计 feed（memory_changes）
- 单二进制 + Docker Compose 部署，支持本地 embeddings profile（BAAI/bge-m3，数据不出本机）

## 适用场景

- 跨会话保存项目决策，换一个 agent 也能找回并追溯到原文笔记
- 把 Obsidian vault 作为知识库导入，供 coding agent 按语义检索
- 小团队自托管共享项目记忆，数据留在自己的 PostgreSQL 里

## 场景标签

`Agent 记忆` `知识库管理` `编码 Agent` · 领域:Agent 开发

## 证据(README 行号)

> L15: **capsa** is a personal memory and knowledge base for AI agents, over one PostgreSQL instance you run yourself: not
> L28: - **No model in retrieval.** A search costs one embeddings call and a sort. A raw note becomes a concept by the age
> L40: capsa beside mem0, Zep and Basic Memory — each as its own documents state it, every fact with its link and the day 

## 星数曲线

```mermaid
xychart-beta
    title "svetlovtech/capsa 星数(近 10 点)"
    x-axis ["2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-16", "2026-12-20", "2026-12-21", "2026-12-26"]
    y-axis "stars" 43 --> 51
    line [44, 45, 46, 45, 46, 47, 49, 50, 49, 49]
```

2026-12-04 44 → 2026-12-26 49（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `c8ce5f57f4a1` · [字段定义](../../DATASET.md)*
