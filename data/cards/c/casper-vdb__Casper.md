# casper-vdb/Casper

⭐ 19 · 推送 2026-12-27 · [GitHub](https://github.com/casper-vdb/Casper) · [官网](https://casper-frontend.pages.dev/) · 组织维护

**面向 AI 与 RAG 应用的向量搜索数据库**

用 Rust 编写的向量搜索数据库，支持存储、搜索与管理向量，定位高负载搜索系统与 RAG 场景。索引采用 HNSW，支持欧氏/L2SQ/余弦/内积四种距离度量与 f32、i8 标量量化。通过 HTTP API 管理集合、索引与增删改查，提供 Python/Go/Rust 客户端库。部署方式为下载二进制或 Docker，默认 standalone 模式，可经 --cluster-role 启动基于 Raft 的多副本集群。运行需设置 LICENSE_TOKEN（README 提供免费 token）。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | — |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- HNSW 索引，支持欧氏/L2SQ/余弦/内积度量
- f32 全精度与 i8 标量量化
- HTTP API 与 Python/Go/Rust 客户端库
- 基于 Raft 的多副本集群模式与 Docker 部署

## 适用场景

- 为 RAG 应用存储和检索向量
- 搭建高负载的实时相似度搜索服务
- 部署多副本向量数据库集群

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L7: **Casper** is a high-performance Vector Search Database, perfectly suited for high-load search systems and AI applic
> L200: ## Cluster Mode

## 星数曲线

```mermaid
xychart-beta
    title "casper-vdb/Casper 星数(近 3 点)"
    x-axis ["2026-12-03", "2026-12-16", "2027-01-02"]
    y-axis "stars" 17 --> 20
    line [18, 19, 19]
```

2026-12-03 18 → 2027-01-02 19（+1）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 high · 依据 README sha `99945b31dadd` · [字段定义](../../DATASET.md)*
