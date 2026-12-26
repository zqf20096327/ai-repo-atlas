# arc-labs-ai/brain-db

⭐ 96 · Rust · Apache-2.0 · 推送 2026-12-25 · [GitHub](https://github.com/arc-labs-ai/brain-db) · [官网](https://docs.arc-labs.ai) · 组织维护

**为 AI agent 提供带溯源与时间有效性的记忆数据库**

面向 agent 技术栈的记忆数据库，将向量检索、图存储、全文索引与抽取流水线合并为单一 Rust 进程。存储 Memory/Entity/Statement/Relation 四类记录，带出处、置信度与双时间戳；检索融合语义（HNSW）、词法（BM25）与实体图三路结果。镜像内置嵌入与抽取模型，可独立启动，LLM 密钥由租户按 BYOK 提供。Apache-2.0，Linux-only，提供 Docker 镜像与源码构建路径。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- Memory/Entity/Statement/Relation 四类记录，带出处与双时间有效性
- HNSW/BM25/实体图三路检索经倒数排名融合
- 三级抽取流水线（pattern→GLiNER→LLM）内置于镜像
- namespace/space 结构化租户隔离，密钥 BLAKE3 哈希认证

## 适用场景

- 为多租户 agent 平台提供结构化长期记忆存储
- 需要回答“何时得知/何时为真”的时间敏感记忆查询
- 替代自拼的向量库+图库+全文索引组合栈

## 场景标签

`Agent 记忆` `向量数据库` · 领域:Agent 开发

## 证据(README 行号)

> L1: brain — a memory database for AI agents
> L13: **A memory database for AI agents.** One Rust core, one wire protocol, one schema — in place of the vector store + 
> L37: Today's agent stacks duct-tape four or five storage systems together: a vector database for similarity, a graph dat

## 星数曲线

```mermaid
xychart-beta
    title "arc-labs-ai/brain-db 星数(近 14 点)"
    x-axis ["2026-11-27", "2026-11-28", "2026-12-02", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-15", "2026-12-16", "2026-12-18", "2026-12-19", "2026-12-25", "2026-12-26"]
    y-axis "stars" 41 --> 101
    line [46, 50, 51, 54, 64, 65, 70, 76, 77, 83, 93, 95, 96, 96]
```

2026-11-27 46 → 2026-12-26 96（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 mid · 依据 README sha `4befa4a2c3de` · [字段定义](../../DATASET.md)*
