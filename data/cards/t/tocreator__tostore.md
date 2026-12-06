# tocreator/tostore

⭐ 67 · Dart · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/tocreator/tostore) · [官网](https://pub.dev/packages/tostore) · 个人维护 · 中文 README

**面向 Flutter/Dart 的多模型数据引擎：本地+分布式，含向量与混合检索**

纯 Dart 实现的嵌入式数据引擎（pub.dev 包 tostore），统一关系表、KV、稠密向量、稀疏向量与文本存储，内置 BM25 全文、向量与稀疏检索及多路召回融合（加权/RRF）。提供声明式 schema 在线变更、ACID 事务、JOIN、表级 TTL、FIFO/LRU 淘汰、ChaCha20-Poly1305 与 AES-256-GCM 加密。Self-Routing 分布式架构支持从本地单机演进到边云多节点集群，README 定位其服务于 LLM 应用、agent 记忆与 RAG 的数据基础，移动/桌面/Web(Wasm/IndexedDB)/服务器多端共用一套 API。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 多模型存储：关系表、KV、稠密/稀疏向量、文本统一 API
- BM25 全文+向量+神经稀疏检索，多路召回融合（加权/RRF）
- 声明式 schema 变更、key 轮换与大规模重构均在线完成
- 纯 Dart SDK 无原生二进制，覆盖移动/桌面/Web/服务器

## 适用场景

- 为 Flutter 应用的核心业务数据提供带约束校验与 JOIN 的本地存储
- 给 agent 建立短期/长期记忆与会话缓存（TTL/LRU 淘汰）
- 在端侧离线可用且加密的 RAG 本地知识库
- 从单机嵌入式库演进到边云协作的多节点集群

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L33: ToStore is a next-generation data engine for the AGI era, covering local, edge, and cloud scenarios with a unified 
> L37: As immersive open worlds, mixed reality, and always-on companion agents move into production, computing extends to 
> L59:  - BM25 full-text search, vector search, and neural sparse retrieval on one chain

## 星数曲线

```mermaid
xychart-beta
    title "tocreator/tostore 星数(近 6 点)"
    x-axis ["2026-11-01", "2026-11-02", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-06"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 67, 67]
```

2026-11-01 66 → 2026-12-06 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-06 · 置信度 high · 依据 README sha `99f1966ea130` · [字段定义](../../DATASET.md)*
