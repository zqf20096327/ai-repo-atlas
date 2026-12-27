# hhblaze/DBreeze

⭐ 582 · C# · BSD-2-Clause · 推送 2026-12-25 · [GitHub](https://github.com/hhblaze/DBreeze) · 个人维护

**面向 .NET 开发者的嵌入式多范式 ACID NoSQL 数据库**

以嵌入式程序集形式提供的 C# .NET 数据管理系统，覆盖 Key-Value 存储、对象层、全文检索、多参数查询，并内置基于 HNSW 的向量数据库层与相似度搜索/聚类，支持 Raft 高可用。多线程、事务性、ACID 兼容，采用 Liana-Trie 索引。运行于 .NET5+/Framework 3.5+/Core/Standard/UWP/Xamarin/Unity，覆盖服务器、桌面、移动与 IoT。通过 NuGet 分发，自 2012 年起在作者生产环境中使用。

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

- 嵌入式 Key-Value/对象/NoSQL 多范式存储，ACID 事务与多线程
- 内置向量数据库层、相似度搜索与聚类（HNSW + TurboQuant 压缩）
- 集成全文/部分匹配文本检索与多参数查询子系统
- 支持 .NET 多平台：Linux/Windows/OS X 及 Xamarin Android/iOS

## 适用场景

- 在 .NET 应用中嵌入 Key-Value/对象存储而不依赖外部数据库进程
- 为应用内置全文检索与向量相似度搜索能力
- 需要事务性、增量备份与 Raft 冗余的本地数据管理

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: DBreeze Database is a professional, open-source, multi-paradigm (embedded Key-Value store, objects, NoSql, text sea
> L60: - Integrated Vector Database Layer / Similarity Search Engine / Clustering, based on HNSW Graphs and TurboQuant vec
> L16: ...for servers, desktops, mobiles and internet-of-things... Made with C#

## 星数曲线

```mermaid
xychart-beta
    title "hhblaze/DBreeze 星数(近 6 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-12-04", "2026-12-24", "2026-12-26", "2026-12-27"]
    y-axis "stars" 580 --> 584
    line [582, 583, 582, 581, 582, 582]
```

2026-11-28 582 → 2026-12-27 582（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 mid · 依据 README sha `cdb6d83d5cf0` · [字段定义](../../DATASET.md)*
