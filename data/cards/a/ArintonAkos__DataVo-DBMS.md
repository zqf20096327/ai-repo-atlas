# ArintonAkos/DataVo-DBMS

⭐ 19 · C# · MIT · 推送 2026-11-27 · [GitHub](https://github.com/ArintonAkos/DataVo-DBMS) · [官网](https://arintonakos.github.io/DataVo-DBMS/) · 个人维护

**给 .NET 开发者的纯 C# 嵌入式数据库，含向量搜索**

面向 .NET 8/9/10 的进程内嵌入式 DBMS：提供 SQL、崩溃安全的 LSM 存储、列式索引、HNSW 向量搜索（含余弦/欧氏距离）、基于 Z-set 增量维护的响应式视图，以及通过 Roslyn 源生成器在构建期编译的 LINQ。无外部服务器、无原生二进制，支持 Native AOT。以 NuGet 包分发（Core/Data/Generators/EF Core 桥/VectorData），另有商业同步附加组件；pre-1.0 阶段，SQL 方言与磁盘格式尚无跨版本兼容保证。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 内置 VECTOR(n) 列与 HNSW/FLAT 向量索引，与普通 SQL 共享同一 WAL 与事务边界
- 两种存储模式：InMemory FlatRowStore 与带 WAL/SSTable 的 LSM
- DBSP 风格增量视图维护（Z-set），写入时 O(1) 更新多表 join 视图
- Roslyn 拦截器在构建期编译 LINQ，零反射、Native AOT 干净发布

## 适用场景

- 在 .NET 应用内嵌 SQL 与向量混合检索，无需独立数据库服务
- 游戏或仪表盘场景对高频事件做增量聚合视图
- 需要单二进制 AOT 发布且不携带原生库的本地 RAG 应用

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L8: **Pure C# embedded database for .NET 8, 9 and 10** — in-process SQL, crash-safe LSM storage, columnar indexes, HNSW 
> L38: - **Built-in SQL + vector search:** Native `VECTOR(n)` columns with SIMD-accelerated `FLAT` (exact) and `HNSW` inde
> L42: **What DataVo is not:** It is not a client/server database. One process owns a database directory (`datavo.lock`), 

## 星数曲线

```mermaid
xychart-beta
    title "ArintonAkos/DataVo-DBMS 星数(近 6 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-23"]
    y-axis "stars" 13 --> 20
    line [14, 15, 16, 18, 19, 19]
```

2026-11-25 14 → 2026-12-23 19（+5）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 mid · 依据 README sha `2060a712e42d` · [字段定义](../../DATASET.md)*
