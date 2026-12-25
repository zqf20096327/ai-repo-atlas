# puffball1567/koutendb

⭐ 21 · Nim · Apache-2.0 · 推送 2026-11-11 · [GitHub](https://github.com/puffball1567/koutendb) · [官网](https://puffball1567.github.io/koutendb/) · 个人维护

**面向 RAG 与 AI 检索的局部性优先文档/向量数据库**

以 Nim 编写的文档与向量数据库，应用可将相关数据放入显式 ring 坐标，读取时先按 ring 缩小工作集，再执行精确余弦排序、过滤、投影与排序，随后构造 LLM 上下文。支持嵌入式模式与 TLS 鉴权的持久化服务器/三节点集群，提供 Rust/TS/Python/PHP/C++/Go 驱动、CLI 与 JSONL 导入导出。README 附带可复现基准与 72 小时集群耐久测试记录，并注明模型权重与语料不随仓库分发。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- ring 一级检索边界 + subring 有界捆绑读取，无需 join 拼装
- 向量检索无外部依赖：先按 ring 收缩候选集再精确余弦排序
- 嵌入式 open(dataDir) 与自托管服务器/集群两种运行形态
- 发布 Rust/JavaScript/TypeScript/PHP/Python/C++/Go 多语言驱动

## 适用场景

- 为 RAG 流水线缩小候选集、降低每查询 token 消耗
- 多租户系统中把查询、备份与授权边界对齐到 ring
- 以一个有界捆绑读取用户详情页相关的多类记录

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L1: # KoutenDB: A Locality-First Database for RAG, AI Retrieval, and Related Data
> L3: **KoutenDB is a locality-first document and vector database.** It lets an
> L9: memory, and tokens a request must process. KoutenDB is useful for RAG and AI
> L126: |Use Rust, TypeScript, Python, PHP, C++, or Go|Driver Installation|

## 星数曲线

```mermaid
xychart-beta
    title "puffball1567/koutendb 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-02", "2026-12-25"]
    y-axis "stars" 19 --> 22
    line [20, 21, 21]
```

2026-11-26 20 → 2026-12-25 21（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `6489889789ed` · [字段定义](../../DATASET.md)*
