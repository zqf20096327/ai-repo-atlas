# milvus-io/milvus

⭐ 46,949 · Go · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/milvus-io/milvus) · [官网](https://milvus.io) · 组织维护

**面向 AI 应用的分布式向量数据库，支持十亿级向量检索**

以 Go/C++ 编写的开源向量数据库，为文本、图像、多模态等非结构化数据的向量近邻检索提供存储与查询。提供 Standalone 单机、分布式与 Milvus Lite（pip 内嵌）三种部署形态；支持 HNSW、IVF、DiskANN 等多种索引、稀疏向量与 BM25 全文检索、混合搜索、元数据过滤、多租户隔离、RBAC/TLS 认证。通过 pymilvus SDK 接入，与 LangChain、LlamaIndex 等工具集成；由 LF AI & Data 基金会托管，Apache 2.0 许可，Zilliz 提供托管云服务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 动量与使用信号

- 维护:`active` — 距上次 push 0.8 天,年发版 42,336 位贡献者
- 涨星:近 1 天 **+9**(自 20261016 起算)
- 安装:pypi 包 `pymilvus` 月下载 3,698,902

## 能力要点

- 支持分布式、K8s 原生部署与 Standalone/Milvus Lite 单机形态
- 支持 HNSW/IVF/DiskANN/CAGRA GPU 索引与 CPU/GPU 硬件加速
- 原生支持 BM25 全文检索与 SPLADE/BGE-M3 稀疏向量的混合搜索
- 提供用户认证、TLS 加密与 RBAC 访问控制

## 适用场景

- 为 RAG 应用搭建向量存储与语义检索后端
- 构建文本/图像搜索与推荐系统
- 十亿级向量规模下做高并发向量检索服务
- 多租户场景下统一管理向量数据与访问权限

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L16: 🐦 Milvus is a high-performance vector database built for scale. It powers AI applications by efficiently organizing
> L75: Milvus is designed to handle vector search at scale. It stores vectors, which are learned representations of unstru
> L134:  Milvus integrates with a comprehensive suite of AI development tools, such as LangChain, LlamaIndex, OpenAI and H

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus 星数(近 27 点)"
    x-axis ["2026-11-26", "2026-11-27", "2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25"]
    y-axis "stars" 46720 --> 46969
    line [46740, 46746, 46752, 46755, 46756, 46771, 46793, 46801, 46810, 46815, 46819, 46829, 46844, 46854, 46851, 46858, 46869, 46876, 46887, 46899, 46910, 46911, 46916, 46923, 46931, 46940, 46949]
```

2026-11-26 46,740 → 2026-12-25 46,949（+209）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-16 · 置信度 high · 依据 README sha `49792b553423` · [字段定义](../../DATASET.md)*
