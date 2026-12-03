# tikoci/rosetta

⭐ 58 · TypeScript · MIT · 推送 2026-12-01 · [GitHub](https://github.com/tikoci/rosetta) · [官网](https://tikoci.github.io/p/rosetta) · 个人维护

**MCP 服务器：让 AI 助手可检索 MikroTik RouterOS 文档与命令库**

以 MCP 服务器形式提供 RouterOS 文档（369 页）、CLI 属性字段、5,333 条命令树、67 个版本历史、155 款硬件规格与 746 条 YouTube 转写等语料的检索访问。检索层不用向量嵌入，而用 SQLite FTS5 全文搜索加 BM25 排序（SQL-as-RAG），无需 API key 与向量库。支持部署为 RouterOS /app 容器或本地 Bun 运行，另含无需 AI 的终端浏览模式。文档仅覆盖 RouterOS v7。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-knowledge` | 知识聚合/清单类 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- SQL-as-RAG：SQLite FTS5 + BM25 排序替代向量嵌入，无需 API key
- 语料含 2,799 属性定义、10,833 CLI 字段、3,162 条性能基准测试
- 可安装为 RouterOS /app 容器，网络内任意 MCP 客户端可连接
- 内置终端 REPL 浏览器，无需 AI 助手即可查询数据库

## 适用场景

- 让 Claude Code/Cursor 等 MCP 客户端查询 RouterOS 命令与文档
- 在 MikroTik 路由器上部署共享的文档检索服务
- 离线浏览设备硬件规格、基准测试与版本变更日志

## 场景标签

`RAG` · 领域:知识与检索

## 证据(README 行号)

> L3: MCP server that gives AI assistants searchable access to MikroTik RouterOS documentation, CLI Reference fields, vers
> L9: Instead of vector embeddings, rosetta uses **SQLite FTS5 full-text search** as the retrieval layer — SQL-as-RAG. For

## 星数曲线

```mermaid
xychart-beta
    title "tikoci/rosetta 星数(近 10 点)"
    x-axis ["2026-10-31", "2026-11-01", "2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-14", "2026-11-19", "2026-11-30", "2026-12-03"]
    y-axis "stars" 49 --> 59
    line [51, 52, 54, 50, 54, 55, 56, 57, 58, 58]
```

2026-10-31 51 → 2026-12-03 58（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `ce36c4666550` · [字段定义](../../DATASET.md)*
