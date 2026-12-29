# hhblaze/DBreeze

⭐ 582 · C# · BSD-2-Clause · 推送 2026-12-27 · [GitHub](https://github.com/hhblaze/DBreeze) · 个人维护

**给 .NET 开发者的嵌入式多范式 NoSQL 数据库**

面向 .NET 平台的嵌入式多范式数据库管理系统：以 Key-Value 存储为核心，集成对象数据库层、全文/部分文本搜索、多参数搜索、基于 HNSW 图的向量相似搜索与聚类，支持 ACID 事务、多线程、Liana-Trie 索引与增量备份。运行于 .NET Framework/.NET Core/.NET Standard/UWP/Xamarin/Unity 等多平台，覆盖 Linux、Windows、OS X 及移动端，自 2012 年起在作者生产环境使用，NuGet 分发。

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

- 嵌入式单程序集，无外部库引用，平台无关
- ACID 事务与多线程读写、死锁消除方案
- 集成向量数据库层/相似搜索/聚类（HNSW + TurboQuant 压缩）
- Liana-Trie 索引免碎片整理，插入性能不随时间变化

## 适用场景

- 为 .NET 桌面/移动/IoT 应用嵌入 Key-Value 持久化
- 在应用内做文本与向量相似度搜索、聚类
- 构建图/对象/文档等复杂数据存储层

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: DBreeze Database is a professional, open-source, multi-paradigm (embedded Key-Value store, objects, NoSql, text sea
> L13: .NET5> / .NET Framework 3.5> / Xamarin MONO Android iOS / .NET Core 1.0> / .NET Standard 1.6> / Universal Windows P
> L62: - Integrated Vector Database Layer / Similarity Search Engine / Clustering, based on HNSW Graphs and TurboQuant vec

## 星数曲线

```mermaid
xychart-beta
    title "hhblaze/DBreeze 星数(近 5 点)"
    x-axis ["2026-11-30", "2026-12-04", "2026-12-24", "2026-12-26", "2026-12-29"]
    y-axis "stars" 580 --> 584
    line [583, 582, 581, 582, 582]
```

2026-11-30 583 → 2026-12-29 582（-1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-28 · 置信度 high · 依据 README sha `793eeddba560` · [字段定义](../../DATASET.md)*
