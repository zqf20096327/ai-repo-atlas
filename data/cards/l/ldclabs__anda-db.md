# ldclabs/anda-db

⭐ 35 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ldclabs/anda-db) · [官网](https://anda.ai) · 组织维护 · 中文 README

**面向 AI Agent 的 Rust 嵌入式知识记忆数据库**

模块化 Rust workspace，核心是嵌入式、带 schema 的文档数据库，内置三种检索方式：B-Tree 精确/范围索引、BM25 全文检索、HNSW 向量相似度检索，并通过倒数排名融合实现混合检索。持久化基于 object_store trait，可在本地文件系统与 S3/GCS/Azure 等云对象存储间迁移，支持增量刷写、checkpoint、崩溃恢复与可选 AES-256-GCM 静态加密。上层提供 KIP 2.0 认知状态协议 SDK 及 Rust/TypeScript 两个参考引擎，面向给 Agent 做长期记忆的开发者。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- B-Tree + BM25 + HNSW 三索引内置，支持混合检索融合
- 基于 object_store 的可移植持久化，本地/云对象存储同一数据模型
- KIP 2.0 协议 SDK 与 Rust/TypeScript 双参考引擎共享一致性测试套件
- 可选静态加密（AES-256-GCM）与多租户分片代理

## 适用场景

- 为 AI Agent 持久化事实、偏好、事件与向量等长期记忆
- 在 Rust 服务内做结构化、词法、语义数据的混合检索
- 私有化/合规部署中把存储留在自有环境
- 多租户记忆平台通过服务层与分片代理扩展

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L8: Anda DB is a modular Rust workspace for building durable AI memory systems.
> L57: Anda DB is designed for applications that need more than a plain key-value
> L60: - long-term memory for AI agents

## 星数曲线

```mermaid
xychart-beta
    title "ldclabs/anda-db 星数(近 4 点)"
    x-axis ["2026-11-22", "2026-11-30", "2026-12-15", "2026-12-21"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-22 33 → 2026-12-21 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a65030641cc7` · [字段定义](../../DATASET.md)*
