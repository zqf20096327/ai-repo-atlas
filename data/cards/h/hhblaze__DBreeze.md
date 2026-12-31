# hhblaze/DBreeze

⭐ 582 · C# · BSD-2-Clause · 推送 2026-12-30 · [GitHub](https://github.com/hhblaze/DBreeze) · 个人维护

**面向 .NET 开发者的嵌入式多范式 NoSQL 数据库**

C# 编写的嵌入式多范式数据管理系统，提供 Key-Value 存储、对象层、全文/部分文本检索、BM25/BM25F 排序检索、多参数查询，以及基于 HNSW 的向量数据库层与相似度搜索/聚类。多线程、ACID 事务，采用 Liana-Trie 索引，支持内存表与磁盘持久化、增量备份、Raft.NET 高可用。运行于 .NET5+/Framework/Core/Standard/UWP/Xamarin/UNITY，覆盖 Linux/Windows/OS X 及 Android/iOS，通过 NuGet 分发，附 PDF/DOCX 文档与 LLM Agents 文档文件。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | BSD-2-Clause |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 嵌入式 .NET 程序集，不依赖其他库
- ACID 事务、多线程，含死锁解决机制
- 集成 BM25/BM25F/Hybrid 排序文本检索
- 基于 HNSW 图与 TurboQuant 压缩的向量层与聚类

## 适用场景

- 在 .NET 应用中嵌入键值/对象存储
- 构建带全文与向量检索的本地数据层
- 作为图/文档/文本搜索等数据存储方案的基础
- 在移动端（Xamarin）与物联网设备上运行嵌入式数据库

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: DBreeze Database is a professional, open-source, multi-paradigm (embedded Key-Value store, objects, NoSql, text sea
> L63: - Integrated Vector Database Layer / Similarity Search Engine / Clustering, based on HNSW Graphs and TurboQuant vec

## 星数曲线

```mermaid
xychart-beta
    title "hhblaze/DBreeze 星数(近 5 点)"
    x-axis ["2026-12-01", "2026-12-04", "2026-12-24", "2026-12-26", "2026-12-31"]
    y-axis "stars" 580 --> 584
    line [583, 582, 581, 582, 582]
```

2026-12-01 583 → 2026-12-31 582（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 high · 依据 README sha `381e23109077` · [字段定义](../../DATASET.md)*
