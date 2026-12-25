# Semafind/semadb

⭐ 33 · Go · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/Semafind/semadb) · [官网](https://semadb.com/) · 组织维护

**给开发者用的多索引混合向量数据库与搜索引擎**

基于文档的多索引、多向量向量数据库/搜索引擎，提供 JSON RESTful API，无需专用客户端或查询语言。支持向量（Vamana 图 ANN）、关键词倒排、地理位置索引及混合加权检索，可量化向量以降低内存占用。以 Go 编写，单二进制部署，支持 Docker/Podman、独立/容器/云多种方式，含集群模式、自动分片、多租户与 Prometheus 指标。限制包括冷启动读取慢（建议 SSD）和仅启动时同步的水平扩缩。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 向量、关键词、Geo、多向量与混合检索可在单请求中组合
- 基于 DiskANN 系列论文的 Vamana 图 ANN 算法
- 单二进制、无额外依赖，提供 REST API 与 Prometheus 指标
- 集群模式、自动分片与多租户

## 适用场景

- 为 AI 应用构建相似度检索后端
- 文档关键词与语义混合搜索
- 基于位置和元数据过滤的组合查询

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L11: SemaDB is a multi-index, multi-vector, document-based vector database / search engine. It is designed to offer a cl
> L21: - **Vector search**: leverage the power of vector search to find similar items and build AI applications. SemaDB us
> L29: - **Simple REST API**: JSON or MessagePack based, restful API for interacting with the database. No need to learn a

## 星数曲线

```mermaid
xychart-beta
    title "Semafind/semadb 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 32 --> 34
    line [33, 33]
```

2026-11-26 33 → 2026-12-25 33（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `1a5ac40bd63b` · [字段定义](../../DATASET.md)*
