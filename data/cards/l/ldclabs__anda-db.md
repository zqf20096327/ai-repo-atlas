# ldclabs/anda-db

⭐ 34 · Rust · MIT · 推送 2026-12-07 · [GitHub](https://github.com/ldclabs/anda-db) · [官网](https://anda.ai) · 组织维护 · 中文 README

**面向 AI Agent 长期记忆的 Rust 嵌入式数据库**

模块化 Rust workspace，核心是内嵌式、带 schema 校验的文档数据库，内置三种检索方式：B-Tree 索引（精确/范围过滤）、BM25 全文索引与 HNSW 向量索引，支持混合检索与倒数排名融合。持久层基于 object_store trait，可运行于内存、本地文件系统、S3/GCS/Azure Blob 等后端，提供检查点、崩溃恢复与可选 AES-256-GCM 静态加密。上层提供 KIP 2.0 认知状态协议 SDK 及两个参考引擎（Rust Cognitive Nexus 与 Cloudflare Durable Objects 上的 TypeScript 引擎），另有 HTTP server、shard proxy 与 Python 绑定。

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

- B-Tree + BM25 + HNSW 三种索引的混合检索与 RRF 融合
- 基于 object_store 的可移植持久层，支持检查点与崩溃恢复
- KIP 2.0 认知协议 SDK 与两个共享一致性测试套件的参考引擎
- 可选 AES-256-GCM 静态加密与分片代理服务

## 适用场景

- 为 AI Agent 持久化事实、偏好、事件与嵌入向量等长期记忆
- 在 Rust 服务内嵌混合检索（词法+语义）
- 在自有环境中部署私有/合规的记忆存储
- 多租户记忆平台经 shard proxy 分片扩展

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L8: Anda DB is a modular Rust workspace for building durable AI memory systems.
> L56: Anda DB is designed for applications that need more than a plain key-value
> L72: - **Agent long-term memory**: persist facts, observations, preferences,

## 星数曲线

```mermaid
xychart-beta
    title "ldclabs/anda-db 星数(近 3 点)"
    x-axis ["2026-11-10", "2026-11-30", "2026-12-09"]
    y-axis "stars" 32 --> 35
    line [33, 34, 34]
```

2026-11-10 33 → 2026-12-09 34（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `a8fd71bc2288` · [字段定义](../../DATASET.md)*
