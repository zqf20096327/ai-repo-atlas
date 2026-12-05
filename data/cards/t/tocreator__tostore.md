# tocreator/tostore

⭐ 67 · Dart · Apache-2.0 · 推送 2026-12-02 · [GitHub](https://github.com/tocreator/tostore) · [官网](https://pub.dev/packages/tostore) · 个人维护 · 中文 README

**面向边缘与 RAG 场景的 Dart 数据引擎：向量+SQL/KV 一体**

以 Dart 包形式发布的本地数据引擎，统一存储关系结构化数据、稠密向量、神经稀疏向量与非结构化文本，内置词法检索、向量检索、稀疏检索与多路召回融合，用于支撑 RAG、本地知识库与长期记忆等场景。提供 KV、结构化表、内存三种模式，支持声明式 schema 变更、表级 TTL、LRU/FIFO 淘汰、JOIN、聚合、ACID 事务、ChaCha20-Poly1305 与 AES-256-GCM 加密及离线使用。面向 Flutter/Dart 开发者，覆盖移动、桌面、Web 与服务器环境。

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

- 统一引擎内支持稠密向量、神经稀疏向量与词法文本检索及多路召回融合
- KV / 结构化表 / 内存三种存储模式，支持 TTL 与 FIFO/LRU 容量淘汰
- 声明式 schema 变更、在线迁移与主键轮换，业务无感
- 内置 ChaCha20-Poly1305 与 AES-256-GCM 加密，离线可用

## 适用场景

- 为 Flutter 应用的 RAG/本地知识库做向量与混合检索存储
- 移动端离线场景下的本地数据持久化与加密存储
- 用内存模式做会话缓存和全局状态管理
- 为 Agent 提供带检索能力的本地长期记忆存储

## 场景标签

`RAG` `向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L37: It unifies relational structured data, dense vectors, neural sparse vectors, and unstructured text in one engine, w
> L39: As computing continues shifting toward edge intelligence, devices are no longer just "content displays". They are i
> L80: Add `tostore` to your `pubspec.yaml`:

## 星数曲线

```mermaid
xychart-beta
    title "tocreator/tostore 星数(近 6 点)"
    x-axis ["2026-10-31", "2026-11-02", "2026-11-21", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 65 --> 70
    line [66, 67, 68, 69, 67, 67]
```

2026-10-31 66 → 2026-12-05 67（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `fb9dc1db49d8` · [字段定义](../../DATASET.md)*
