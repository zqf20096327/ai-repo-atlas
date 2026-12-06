# hhblaze/DBreeze

⭐ 582 · C# · BSD-2-Clause · 推送 2026-12-03 · [GitHub](https://github.com/hhblaze/DBreeze) · 个人维护

**为 .NET 开发者提供嵌入式多范式 ACID NoSQL 存储**

用 C# 编写的嵌入式多范式数据库管理系统，涵盖键值存储、对象存储、全文/多参数搜索、向量相似度搜索与聚类（基于 HNSW 图）。多线程、事务性、ACID 兼容，采用 Liana-Trie 索引，无需整理碎片。运行于 .NET5+/.NET Framework/.NET Core/.NET Standard/Xamarin/UWP/UNITY 等平台，覆盖服务器、桌面、移动与物联网设备，通过 NuGet 分发，文档提供 PDF/HTML 与面向 LLM Agent 的 markdown 版本。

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

- 嵌入式 .NET 程序集，不依赖其他库，跨 Linux/Windows/OS X/Android/iOS
- 集成向量数据库层、相似度搜索引擎与聚类（HNSW + TurboQuant 压缩）
- 多线程 ACID 事务、增量备份、Raft.NET 高可用
- 提供 DBreeze_skill.md 供 LLM Agent 使用

## 适用场景

- 在 .NET 应用中嵌入键值/对象存储而无需独立数据库服务
- 需要带向量相似度搜索的本地数据层
- 移动端（Xamarin/Unity）与物联网设备的本地持久化

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: DBreeze Database is a professional, open-source, multi-paradigm (embedded Key-Value store, objects, NoSql, text sea
> L60: - Integrated Vector Database Layer / Similarity Search Engine / Clustering, based on HNSW Graphs and TurboQuant vec

## 星数曲线

```mermaid
xychart-beta
    title "hhblaze/DBreeze 星数(近 8 点)"
    x-axis ["2026-11-06", "2026-11-10", "2026-11-20", "2026-11-25", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-06"]
    y-axis "stars" 580 --> 584
    line [582, 581, 582, 583, 582, 583, 582, 582]
```

2026-11-06 582 → 2026-12-06 582（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `da203b93181f` · [字段定义](../../DATASET.md)*
