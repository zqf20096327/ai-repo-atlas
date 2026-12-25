# ldclabs/anda-db

⭐ 35 · Rust · MIT · 推送 2026-12-23 · [GitHub](https://github.com/ldclabs/anda-db) · [官网](https://anda.ai) · 组织维护 · 中文 README

**为 AI Agent 构建持久化知识记忆的 Rust 嵌入式数据库**

模块化 Rust workspace，核心是内嵌的 schema 感知文档数据库，内置三种检索模式：B-Tree 索引（精确/范围过滤）、BM25 全文检索、HNSW 向量相似度检索，并以倒数排序融合实现混合检索。持久层基于 object_store 抽象，同一套逻辑可运行于本地文件系统、内存或 S3/GCS/Azure Blob 等云对象存储，支持增量刷盘、检查点、崩溃恢复与可选 AES-256-GCM 静态加密。上层提供 KIP 2.0（知识交互协议）SDK 及 Rust 与 TypeScript 两个参考引擎（Cognitive Nexus 与 Cloudflare Durable Objects 上的 kip-do）。面向需要为 Agent 持久化事实、偏好、嵌入与知识图谱记忆的 Rust 开发者。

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

- B-Tree + BM25 + HNSW 三种索引内置，支持混合检索
- 基于 object_store 抽象的可移植持久层，支持检查点与崩溃恢复
- KIP 2.0 认知状态协议 SDK 与两个通过一致性套件验证的参考引擎
- 可选 AES-256-GCM 静态加密，存储保留在自有环境

## 适用场景

- 为单个或多个 AI Agent 持久化事实、观察、偏好与嵌入向量
- 在 Rust 服务内做结构化、词法与语义数据的混合检索
- 以 KIP 记录谁在什么证据下主张了什么的知识图谱记忆
- 本地文件系统开发、生产环境切换到云对象存储的部署

## 场景标签

`知识图谱` `向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L8: Anda DB is a modular Rust workspace for building durable AI memory systems.
> L63: - long-term memory for AI agents
> L76: - **Agent long-term memory**: persist facts, observations, preferences,

## 星数曲线

```mermaid
xychart-beta
    title "ldclabs/anda-db 星数(近 4 点)"
    x-axis ["2026-11-26", "2026-11-30", "2026-12-15", "2026-12-25"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-26 33 → 2026-12-25 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `13129a405aee` · [字段定义](../../DATASET.md)*
