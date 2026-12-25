# casper-vdb/Casper

⭐ 19 · 推送 2026-11-16 · [GitHub](https://github.com/casper-vdb/Casper) · [官网](https://casper-frontend.pages.dev/) · 组织维护

**面向 AI/RAG 应用的高性能向量搜索数据库**

用 Rust 编写的向量搜索数据库，提供向量存储、检索与管理，内置 HNSW 索引，支持 Euclidean/L2SQ/Cosine/Inner-Product 距离度量与 f32/i8 标量量化。以二进制发布或 Docker 镜像运行，默认 standalone 模式，可通过 Raft 日志组成全副本集群；通过 REST API（端口 7222）管理集合与搜索，提供 Python/Go/Rust 客户端库。运行需设置 LICENSE_TOKEN 环境变量（README 提供免费 token）。README 以内部基准测试与 Qdrant 对比展示性能数据。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HNSW 索引，支持 4 种距离度量与 f32/i8 量化
- Raft 集群模式：全副本、任意节点可为主
- REST API 与 Python/Go/Rust 客户端库
- README 提供免费 license token

## 适用场景

- 为 RAG 应用存储和检索嵌入向量
- 高并发实时相似度搜索服务
- 以集群模式部署可扩展的向量检索后端
- 图像搜索与推荐系统场景的向量检索

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L7: **Casper** is a high-performance Vector Search Database, perfectly suited for high-load search systems and AI applic
> L9: Casper is built using Rust 🦀 for performance and reliability. Casper clients Python • Go • Rust
> L195: Casper exposes an HTTP API for managing collections, indexing (HNSW), inserts/updates/deletes, and search. For ful

## 星数曲线

```mermaid
xychart-beta
    title "casper-vdb/Casper 星数(近 3 点)"
    x-axis ["2026-11-26", "2026-12-16", "2026-12-25"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-11-26 18 → 2026-12-25 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `f32a7f32307e` · [字段定义](../../DATASET.md)*
