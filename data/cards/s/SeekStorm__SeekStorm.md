# SeekStorm/SeekStorm

⭐ 1,945 · Rust · Apache-2.0 · 推送 2026-12-14 · [GitHub](https://github.com/SeekStorm/SeekStorm) · [官网](https://seekstorm.com) · 个人维护

**给应用与 Agent 提供毫秒级词法/向量/混合搜索的 Rust 库与服务器**

Rust 实现的搜索引擎，同时以三种形态提供：进程内库（cargo add）、多租户 REST 服务器（含嵌入式 Web UI、API key 管理、CSV/JSON/NDJSON/PDF 摄取）、以及面向 AI Agent 的 MCP 服务器。双引擎架构：倒排索引（BM25F、6 种分词器含中文分词、39 语言词干化）加 IVF ANN 向量索引，查询级融合（RRF），支持实时索引、分面、地理搜索、纠错补全。提供 Python/TypeScript/Rust/C#/Java SDK，Apache 2.0 许可，2020 年起投入生产。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 词法（BM25F）+ 向量（IVF ANN）双引擎，按查询选择或以 RRF 融合
- 内置 MCP 服务器供 Claude Desktop、Cursor 等 Agent 客户端调用搜索
- 库/服务器/云共用同一二进制索引，无需重建
- REST API、多租户、嵌入式 Web UI 与五语言客户端 SDK

## 适用场景

- 为网站或应用搭建商品/站内搜索（分面、纠错、即时搜索）
- 给 RAG 与 Agent 提供经 MCP 的混合检索
- 对自有 JSON/CSV/NDJSON/PDF 数据建搜索引擎
- 以库形式嵌入应用，无需单独运行服务器

## 场景标签

`语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: Sub-millisecond lexical, vector &amp; hybrid search in Rust.
> L48: |🤖 **Agent-ready**|Built-in MCP server for RAG and agentic search.|
> L177: The MCP server runs as a child process over stdio and embeds SeekStorm directly: no server process or network conn

## 星数曲线

```mermaid
xychart-beta
    title "SeekStorm/SeekStorm 星数(近 14 点)"
    x-axis ["2026-11-17", "2026-11-18", "2026-11-19", "2026-11-22", "2026-11-27", "2026-11-28", "2026-11-30", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16"]
    y-axis "stars" 1937 --> 1946
    line [1938, 1939, 1938, 1939, 1941, 1942, 1941, 1942, 1943, 1942, 1943, 1944, 1945, 1945]
```

2026-11-17 1,938 → 2026-12-16 1,945（+7）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 mid · 依据 README sha `a44b50cacf03` · [字段定义](../../DATASET.md)*
