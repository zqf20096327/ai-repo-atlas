# HeliosDatabase/HeliosDB-Nano

⭐ 13 · Rust · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/HeliosDatabase/HeliosDB-Nano) · [官网](https://www.heliosdb.com) · 组织维护

**Rust 单二进制数据库：兼容 PG/MySQL，含向量、BM25、分支与 MCP**

以单个自包含二进制（约 71 MB）或可嵌入 Rust crate 形式提供的数据库，同一 ACID 存储同时支持 PostgreSQL wire、MySQL wire 与 HTTP（PostgREST/BaaS）三种协议。功能覆盖 HNSW/PQ 向量检索、BM25 全文检索、copy-on-write 分支与时间旅行、物理复制与分片、内置 JWT 认证/REST/Realtime 的 BaaS。面向需要多协议数据库的开发者，另提供 MCP 服务器与 19 个 SKILL.md agent 技能包，README 含大量与 PostgreSQL 的基准对比数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 单进程三协议引擎：PG wire、MySQL wire、HTTP/PostgREST 共享同一存储
- O(1) copy-on-write 分支与 AS OF 时间旅行，SQL 三方 MERGE
- 内置 HNSW/PQ 向量检索与 BM25 全文检索，无需扩展
- 内置 MCP 服务器与 19 个捆绑 SKILL.md 技能（Claude Code/Codex CLI/OpenCode）

## 适用场景

- 一套二进制同时服务 PG 与 MySQL 客户端连接
- 为 RAG 应用提供向量检索加全文检索的存储层
- 用分支沙箱做测试环境隔离或时间旅行查询
- 给 AI agent 提供带 MCP 接口的本地数据库

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L13: **A single self-contained binary (~71 MB, ~28 MB download) or embeddable Rust crate unifying transactional SQL (SQL
> L27: - **Agent-Native Operations:** Built-in role-governed MCP server (`heliosdb-nano mcp serve`), AST code-graph + Grap

## 星数曲线

```mermaid
xychart-beta
    title "HeliosDatabase/HeliosDB-Nano 星数(近 4 点)"
    x-axis ["2026-12-17", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 11 --> 14
    line [13, 12, 13, 13]
```

2026-12-17 13 → 2027-01-01 13（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `e66ddf504fc6` · [字段定义](../../DATASET.md)*
