# lancedb/lancedb

⭐ 12,048 · Rust · Apache-2.0 · 推送 2026-12-06 · [GitHub](https://github.com/lancedb/lancedb) · [官网](https://lancedb.com/docs) · 组织维护

**面向 AI/ML 应用的嵌入式多模态向量检索数据库**

基于 Lance 列式格式的向量数据库，支持在应用进程内运行（Embedded），数据可存于本地磁盘或对象存储。提供向量相似度搜索、全文搜索与 SQL 查询，可存储/查询/过滤向量、元数据及文本、图像、视频、点云等多模态数据；支持零拷贝、自动数据版本管理与 GPU 构建向量索引。提供 Python、TypeScript、Rust SDK 与 REST API，并与 LangChain、LlamaIndex、DuckDB 等集成。企业版提供分布式搜索与安全能力。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 毫秒级检索数十亿向量的向量搜索与先进索引
- 向量相似度搜索、全文搜索与 SQL 三种查询方式
- 多模态数据（文本/图像/视频/点云）存储与过滤
- 零拷贝、自动版本管理，GPU 构建向量索引

## 适用场景

- 为多模态 AI 应用搭建向量检索与语义搜索
- 在本地或对象存储中管理 PB 级向量与元数据
- 结合 LangChain/LlamaIndex 构建 RAG 应用
- 构建推荐系统与图像相似度搜索

## 场景标签

`向量数据库` `语义搜索` `RAG` `推荐系统` · 领域:知识与检索

## 证据(README 行号)

> L17: LanceDB is designed for fast, scalable, and production-ready vector search. It is built on top of the Lance columna
> L30: - **Comprehensive Search**: Support for vector similarity search, full-text search and SQL.
> L40: - **Seamless Integration**: Python, Node.js, Rust, and REST APIs for easy integration. Native Python and Javascript

## 星数曲线

```mermaid
xychart-beta
    title "lancedb/lancedb 星数(近 26 点)"
    x-axis ["2026-11-07", "2026-11-08", "2026-11-10", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-14", "2026-11-15", "2026-11-16", "2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07"]
    y-axis "stars" 11731 --> 12076
    line [11759, 11859, 11875, 11881, 11886, 11894, 11900, 11906, 11913, 11920, 11936, 11947, 11954, 11964, 11968, 11973, 11984, 11995, 11998, 12001, 12008, 12026, 12035, 12041, 12046, 12048]
```

2026-11-07 11,759 → 2026-12-07 12,048（+289）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-02 · 置信度 high · 依据 README sha `77cc3ff10e01` · [字段定义](../../DATASET.md)*
