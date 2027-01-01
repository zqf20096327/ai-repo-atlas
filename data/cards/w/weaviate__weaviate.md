# weaviate/weaviate

⭐ 17,023 · Go · NOASSERTION · 推送 2026-12-31 · [GitHub](https://github.com/weaviate/weaviate) · [官网](https://weaviate.io/developers/weaviate/) · 组织维护

**云原生向量数据库：面向 AI 应用的向量检索与 RAG 存储**

以 Go 编写的开源向量数据库，同时存储对象与向量，在单一查询接口中组合向量相似检索、BM25 关键词过滤、RAG 生成检索与重排序。支持导入时用集成模型自动向量化，或直接写入预计算向量；内置多租户、副本、RBAC 授权与向量压缩。提供 REST/gRPC/GraphQL API 与 Python/JS/Java/Go/C# 客户端库；通过 Docker、Kubernetes 或 Weaviate Cloud 部署，wl/ 目录下文件需商业许可密钥。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `none` | NOASSERTION |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 1.7 天,年发版 100,161 位贡献者
- 涨星:近 1 天 **+0**(自 20261016 起算)
- 安装:npm 包 `skills` 月下载 23,786,800

## 能力要点

- 向量检索 + BM25 关键词过滤 + 图像搜索的组合查询
- 内置生成检索（RAG）与重排序能力
- 多租户、副本、RBAC、水平扩展与向量压缩
- REST、gRPC、GraphQL 三种 API，五种语言的官方客户端库

## 适用场景

- 为 RAG 系统提供向量存储与混合检索
- 构建语义搜索、图像搜索与推荐引擎
- 为聊天机器人与内容分类应用提供检索后端

## 场景标签

`向量数据库` `语义搜索` `RAG` `推荐系统` · 领域:知识与检索

## 证据(README 行号)

> L8: **Weaviate** is a cloud-native vector database that stores both objects and vectors, enabling semantic search at sca
> L74: Weaviate exposes REST API, gRPC API, and GraphQL API to communicate with the database server.

## 星数曲线

```mermaid
xychart-beta
    title "weaviate/weaviate 星数(近 25 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-28", "2026-12-31", "2027-01-01"]
    y-axis "stars" 16968 --> 17028
    line [16973, 16980, 16982, 16984, 16983, 16985, 16987, 16992, 16994, 16993, 16996, 16998, 17000, 16999, 17003, 17002, 17004, 17005, 17010, 17013, 17014, 17018, 17021, 17023, 17023]
```

2026-12-02 16,973 → 2027-01-01 17,023（+50）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-31 · 置信度 mid · 依据 README sha `263f260b54e8` · [字段定义](../../DATASET.md)*
