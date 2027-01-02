# TowayWorld/tostore

⭐ 117 · Dart · Apache-2.0 · 推送 2026-12-29 · [GitHub](https://github.com/TowayWorld/tostore) · [官网](https://pub.dev/packages/tostore) · 组织维护 · 中文 README

**面向端边云的 Dart/Flutter 多模型数据引擎，支撑 RAG 与 Agent 存储**

纯 Dart 实现的嵌入式数据引擎，统一关系表、KV、稠密向量、神经稀疏向量与文本五类数据模型，内置 BM25 全文检索、向量检索与多路混合召回（加权/RRF）。支持声明式 schema 在线变更、自路由分布式节点、ACID 事务、JOIN、表级 TTL、FIFO/LRU 容量淘汰、ChaCha20-Poly1305 与 AES-256-GCM 静态加密。可作本地嵌入式库使用，也可扩展为云边多节点集群；README 中其数据能力面向 LLM 应用、RAG、Agent 短长期记忆等场景，本身不执行模型推理。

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

- 统一存储关系表/KV/稠密向量/稀疏向量/文本，单一查询链完成 BM25+向量+稀疏混合检索
- 声明式 schema 在线变更、键轮换与大规模重构不停服
- Self-Routing 分布式节点架构，弹性水平扩展，多种分布式主键算法
- 纯 Dart SDK 无原生二进制，覆盖移动/桌面/服务器/Web (Wasm/IndexedDB)

## 适用场景

- 为 RAG 与本地知识库提供混合检索的数据底座
- 管理 Agent 的短期/长期记忆与多租户数据隔离
- Flutter 应用离线加密存储与响应式 UI 刷新
- 从本地嵌入式库演进为云边协同的多节点集群

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L37: As immersive open worlds, mixed reality, and always-on companion agents move into production, computing extends to 
> L53:  - Unified API across mobile, desktop, server, and Web (Wasm / IndexedDB)
> L59:  - BM25 full-text search, vector search, and neural sparse retrieval on one chain

## 星数曲线

```mermaid
xychart-beta
    title "TowayWorld/tostore 星数(近 10 点)"
    x-axis ["2026-12-13", "2026-12-17", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-28", "2026-12-30", "2026-12-31", "2027-01-01", "2027-01-02"]
    y-axis "stars" 73 --> 112
    line [76, 77, 79, 84, 87, 88, 98, 101, 109, 109]
```

2026-12-13 76 → 2027-01-02 109（+33）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `0457899ac385` · [字段定义](../../DATASET.md)*
