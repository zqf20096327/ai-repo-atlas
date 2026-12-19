# ldclabs/anda-db

⭐ 35 · Rust · MIT · 推送 2026-12-14 · [GitHub](https://github.com/ldclabs/anda-db) · [官网](https://anda.ai) · 组织维护 · 中文 README

**面向 AI Agent 的 Rust 嵌入式知识记忆数据库**

一个模块化 Rust 工作区，核心是内嵌、带 schema 的文档数据库，内置 B-Tree 精确/范围过滤、BM25 全文检索和 HNSW 向量相似度三种检索模式，并通过 reciprocal-rank fusion 做混合检索。持久化基于 object_store trait，可切换本地文件系统、S3、GCS、Azure Blob 等后端，支持增量刷盘、检查点、崩溃恢复与可选 AES-256-GCM 静态加密。上层提供 KIP 2.0 认知状态协议 SDK 及 Rust/TypeScript 两个参考引擎，用于记录 Agent 的断言、证据与信念投影。需要 Rust 1.95+，0.13/0.14 各版本间存在破坏性升级。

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

- B-Tree + BM25 + HNSW 三种索引内嵌，无需外部数据库服务
- 基于 object_store 的可移植持久化：本地/云对象存储/内存多后端
- KIP 2.0 SDK 与两个参考引擎共享一致性测试套件
- 多部署形态：嵌入式库、HTTP 服务、分片代理、Cloudflare Durable Objects、Python 绑定

## 适用场景

- 为 AI Agent 持久化长期记忆（事实、偏好、事件、向量）
- 在 Rust 服务内做结构化+词法+语义的混合检索
- 记录知识图谱式的断言与证据溯源（谁在何时依据什么主张什么）
- 私有化/受监管环境下部署自带加密的存储

## 场景标签

`Agent 记忆` `知识图谱` `向量数据库` `多模态` · 领域:Agent 开发

## 证据(README 行号)

> L8: Anda DB is a modular Rust workspace for building durable AI memory systems.
> L56: Anda DB is designed for applications that need more than a plain key-value
> L59: - long-term memory for AI agents

## 星数曲线

```mermaid
xychart-beta
    title "ldclabs/anda-db 星数(近 4 点)"
    x-axis ["2026-11-20", "2026-11-30", "2026-12-15", "2026-12-19"]
    y-axis "stars" 32 --> 36
    line [33, 34, 35, 35]
```

2026-11-20 33 → 2026-12-19 35（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-09 · 置信度 high · 依据 README sha `ee20db8deace` · [字段定义](../../DATASET.md)*
