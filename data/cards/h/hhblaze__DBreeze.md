# hhblaze/DBreeze

⭐ 581 · C# · BSD-2-Clause · 推送 2026-12-23 · [GitHub](https://github.com/hhblaze/DBreeze) · 个人维护

**面向 .NET 开发者的嵌入式多范式 NoSQL 数据库**

用 C# 编写的嵌入式数据库管理系统，提供键值存储、对象存储、全文/部分文本检索、多参数检索、向量相似度检索与聚类（基于 HNSW 与 TurboQuant 压缩）。支持 ACID 事务、多线程、增量备份、嵌套表，运行于 .NET5+/.NET Framework/.NET Core/Xamarin/UWP/UNITY 等平台，覆盖服务器、桌面、移动与 IoT 设备。通过 NuGet 分发，DLL 带数字签名与防篡改保护。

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
- ACID 事务、多线程、死锁解决机制
- 内置向量数据库层/相似度检索/聚类（HNSW + TurboQuant）
- 提供 LLM Agents 文档（DBreeze_skill.md）

## 适用场景

- 在 .NET 应用中嵌入键值/对象数据存储
- 为应用增加全文检索与向量相似度检索能力
- 在 Android/iOS/UNITY 等平台做本地数据管理

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: DBreeze Database is a professional, open-source, multi-paradigm (embedded Key-Value store, objects, NoSql, text sea
> L13: .NET5> / .NET Framework 3.5> / Xamarin MONO Android iOS / .NET Core 1.0> / .NET Standard 1.6> / Universal Windows P
> L60: - Integrated Vector Database Layer / Similarity Search Engine / Clustering, based on HNSW Graphs and TurboQuant vec

## 星数曲线

```mermaid
xychart-beta
    title "hhblaze/DBreeze 星数(近 5 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-29", "2026-12-04", "2026-12-24"]
    y-axis "stars" 580 --> 584
    line [583, 582, 583, 582, 581]
```

2026-11-25 583 → 2026-12-24 581（-2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `a5e5e9640a8f` · [字段定义](../../DATASET.md)*
