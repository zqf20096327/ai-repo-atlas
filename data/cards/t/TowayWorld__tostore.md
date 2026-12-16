# TowayWorld/tostore

⭐ 76 · Dart · Apache-2.0 · 推送 2026-12-12 · [GitHub](https://github.com/TowayWorld/tostore) · [官网](https://pub.dev/packages/tostore) · 组织维护

**面向 RAG/Agent 的跨平台统一数据引擎：向量、KV、SQL、全文检索一体**

以纯 Dart SDK 发布的嵌入式数据引擎，统一关系表、KV、稠密/稀疏向量与文本四种数据模型，内置 BM25 全文、向量检索、神经稀疏检索及多路召回融合（加权/RRF）。提供三种模式：KV、结构化表、内存模式；支持运行时声明式 schema 演进、JOIN、聚合、TTL、FIFO/LRU 淘汰、事务、多空间隔离与静态加密（ChaCha20-Poly1305/AES-256-GCM）。架构上含 Self-Routing 分布式节点与多种分布式主键算法，可从本地嵌入式扩展为多节点集群。经由 pub.dev 以 `tostore` 包分发。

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

- 单引擎统一关系表、KV、稠密/稀疏向量与文本，BM25+向量+稀疏检索一条链
- 纯 Dart SDK 无原生二进制，统一移动/桌面/服务器/Web (Wasm/IndexedDB) API
- 声明式 schema 在线变更、键轮换与数据重构不停服
- Self-Routing 分布式节点架构与 timestampBased 等分布式主键算法

## 适用场景

- 为 RAG 和本地知识库存储与混合检索向量及文本数据
- 为 Agent 提供长期记忆存储与多租户数据隔离
- 移动/桌面应用的嵌入式离线优先数据库
- 用内存模式做 TTL/LRU 缓存与全局状态管理

## 场景标签

`RAG` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L33: ToStore is a next-generation data engine for the AGI era, covering local, edge, and cloud scenarios with a unified 
> L53:  - Unified API across mobile, desktop, server, and Web (Wasm / IndexedDB)
> L59:  - BM25 full-text search, vector search, and neural sparse retrieval on one chain

## 星数曲线

```mermaid
xychart-beta
    title "TowayWorld/tostore 星数(近 2 点)"
    x-axis ["2026-12-13", "2026-12-16"]
    y-axis "stars" 75 --> 77
    line [76, 76]
```

2026-12-13 76 → 2026-12-16 76（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-12 · 置信度 high · 依据 README sha `7b91d56f1a15` · [字段定义](../../DATASET.md)*
