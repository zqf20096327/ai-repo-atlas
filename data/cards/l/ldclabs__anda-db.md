# ldclabs/anda-db

⭐ 35 · Rust · MIT · 推送 2026-12-31 · [GitHub](https://github.com/ldclabs/anda-db) · [官网](https://anda.ai) · 组织维护 · 中文 README

**为 AI Agent 提供持久知识记忆的 Rust 嵌入式数据库**

模块化 Rust workspace，核心是一个嵌入式、带 schema 的文档数据库，内置 B-Tree、BM25、HNSW 三种检索模式，支持混合检索（倒数排名融合）。持久层基于 object_store 抽象，可从本地文件系统切换到 S3/GCS/Azure 等云对象存储，支持检查点、崩溃恢复与可选 AES-256-GCM 静态加密。上层提供 KIP 2.0 认知状态协议 SDK 及两个参考引擎（Rust Cognitive Nexus 与跑在 Cloudflare Durable Objects 上的 TypeScript 引擎）。面向需要在 Rust 服务内嵌 Agent 长期记忆与知识图谱记忆的开发者。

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

- 嵌入式引擎，无强制外部服务依赖
- B-Tree + BM25 + HNSW 混合检索（倒数排名融合）
- 基于 object_store 的可移植持久层，支持增量刷新与崩溃恢复
- KIP 2.0 SDK 与双参考引擎共享一致性测试套件

## 适用场景

- 为单个或多个 Agent 持久化事实、观察、偏好与向量
- 在 Rust 服务内部署嵌入式混合检索
- 私有化/受监管环境下的本地存储部署
- 多租户记忆平台，通过 shard-proxy 分片扩展

## 场景标签

`Agent 记忆` `向量数据库` `知识图谱` · 领域:Agent 开发

## 证据(README 行号)

> L8: Anda DB is a modular Rust workspace for building durable AI memory systems.
> L65: - long-term memory for AI agents
> L78: - **Agent long-term memory**: persist facts, observations, preferences,

## 星数曲线

```mermaid
xychart-beta
    title "ldclabs/anda-db 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-15", "2027-01-02"]
    y-axis "stars" 33 --> 36
    line [34, 35, 35]
```

2026-12-03 34 → 2027-01-02 35（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `e00316f77ed6` · [字段定义](../../DATASET.md)*
