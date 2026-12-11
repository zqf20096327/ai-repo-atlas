# rush-db/rushdb

⭐ 393 · Rust · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/rush-db/rushdb) · [官网](https://rushdb.com) · 组织维护 · 中文 README

**面向 AI 应用与 agent 的单二进制数据库：图/向量/分析一体**

Rust 编写的开源数据库引擎（Apache-2.0），将嵌套 JSON、CSV、SQL、Cypher 等输入存储为带类型的图记录，同一份数据支持关系查询、向量（精确/HNSW）、BM25 全文与混合搜索及聚合。每次写入维护一份标签、字段、类型与值的实时 schema 目录，供 agent 查询前读取。提供 HTTP、PostgreSQL wire、Bolt、gRPC 与 MCP 协议接入，附 Python/TypeScript SDK、MCP server 与 LangChain/LlamaIndex 集成；RushDB Cloud 为托管版本，附加托管嵌入、自然语言搜索等云专属功能。Windows 无原生支持，需 WSL 2 或 Docker。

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

- 实时 schema 目录：agent 查询前读取存在的标签/字段/值，不需猜测字段名
- 同一记录支持图关系查询、向量/HNSW 与 BM25 混合搜索及聚合
- 单 Rust 二进制，支持 HTTP/PostgreSQL wire/gRPC/Bolt/MCP 多协议
- 部署覆盖 Docker/Compose/Kubernetes Helm/Linux 云脚本/Fly.io 等平台

## 适用场景

- 为 agent 提供带来源的记忆存储（按用户/agent/会话划分记录）
- 企业知识库与 RAG：文档、CRM 数据入库后向量与 BM25 联合检索
- 让 agent 读取 schema 目录后生成 SQL/Cypher/聚合做数据分析
- 需要 schema 随写入自动演化的应用（JSON 写入、类型推断、免迁移）

## 场景标签

`向量数据库` `语义搜索` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L7: **Graph, vector and analytics on the same records. Every write keeps a live schema of labels, fields and values, so 
> L23: fields, types and values that exist, so an agent queries real fields. Connect
> L144: - **Agent memory.** Memories are records scoped by user, agent or session and

## 星数曲线

```mermaid
xychart-beta
    title "rush-db/rushdb 星数(近 19 点)"
    x-axis ["2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-25", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-11"]
    y-axis "stars" 322 --> 399
    line [328, 341, 353, 367, 373, 374, 375, 376, 380, 383, 382, 383, 386, 387, 388, 389, 392, 393, 393]
```

2026-11-12 328 → 2026-12-11 393（+65）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-07 · 置信度 high · 依据 README sha `7ee400fa69a3` · [字段定义](../../DATASET.md)*
