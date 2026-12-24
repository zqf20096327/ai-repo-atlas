# xerj-org/xerj

⭐ 27,994 · Rust · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/xerj-org/xerj) · [官网](https://xerj.org) · 组织维护

**为 bot 与 agent 提供索引检索、代码搜索与记忆的 MCP 搜索引擎**

单个 Rust 二进制的本地搜索引擎与 MCP 服务器，索引代码、文档、日志、JSONL/CSV 与 PDF，支持 BM25 全文、向量与混合检索、代码搜索和 agent 记忆（/_memory），并提供与 Elasticsearch 兼容的 API，通过 ES-YAML 一致性测试 1448/1458。主打 reference coding：agent 先检索已索引的开源仓库再写代码。rc.101 起 release 二进制内置专有的 XERJ Query 模型，提供 /_facts 问答路由，但源码构建不含该模型；引擎源码为 Apache-2.0。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 单 Rust 二进制提供 BM25/向量/混合检索、代码搜索与 agent 记忆
- Elasticsearch 兼容 API，无需 JVM，ES-YAML 一致性 1448/1458
- MCP 集成：xerj init 一条命令接入 Claude Code/Cursor
- Query 模型离线运行于 CPU，无嵌入、无 GPU（仅 release 二进制）

## 适用场景

- 给编码 agent 建立仓库索引，检索参考实现再写代码
- 为 agent 提供跨会话的持久记忆命名空间
- 作为无 JVM 的 Elasticsearch 兼容检索后端
- 对本地文档/PDF/日志建索引做 RAG 检索

## 场景标签

`Agent 记忆` `RAG` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L34:  Why XERJ, built for agents: search, memory and a familiar API in one Rust binary. Reference coding: 2.7 times fewe
> L118: **Local-first search engine and MCP server for AI agents.** One Rust binary indexes code, docs,

## 星数曲线

```mermaid
xychart-beta
    title "xerj-org/xerj 星数(近 27 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24"]
    y-axis "stars" 19479 --> 28819
    line [20257, 21505, 21639, 22281, 22529, 22739, 23021, 23315, 23543, 23736, 24199, 25114, 25672, 26741, 26897, 26803, 26994, 27194, 27275, 27398, 27601, 27752, 27583, 27884, 28021, 28031, 28041]
```

2026-11-25 20,257 → 2026-12-24 28,041（+7,784）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-15 · 置信度 mid · 依据 README sha `07403afc8ba2` · [字段定义](../../DATASET.md)*
