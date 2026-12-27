# milvus-io/milvus

⭐ 46,957 · Go · Apache-2.0 · 推送 2026-12-26 · [GitHub](https://github.com/milvus-io/milvus) · [官网](https://milvus.io) · 组织维护 · 中文 README

**面向开发者的分布式向量数据库：存储与检索大规模向量**

用 Go 和 C++ 编写的云原生向量数据库，支持分布式与单机（Standalone）部署，另有通过 pip 安装的轻量版 Milvus Lite。核心能力是向量 ANN 检索：支持 HNSW、IVF、FLAT、SCANN、DiskANN 等索引类型、GPU 索引（CAGRA）、标量元数据过滤、BM25 全文检索与稀疏/稠密混合检索，并提供用户认证、TLS、RBAC。通过 pymilvus SDK 接入，生态集成 LangChain、LlamaIndex 等，配套 Attu 图形管理工具与 Prometheus/Grafana 监控。项目归 LF AI & Data 基金会，Apache 2.0 许可，Zilliz 为主要贡献者并提供托管云服务。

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

- 支持 HNSW/IVF/SCANN/DiskANN 等多种向量索引与 GPU 索引（CAGRA）
- 分布式架构支持计算存储分离、横向扩展与 K8s 部署，另有 Standalone 与 pip 安装的 Milvus Lite
- 原生支持 BM25 全文检索与 SPLADE/BGE-M3 稀疏向量，可做混合检索与重排
- 提供用户认证、TLS 加密与 RBAC 访问控制

## 适用场景

- 为 RAG 应用搭建向量存储与检索层
- 构建文本/图像语义搜索系统
- 搭建推荐系统
- 亿级向量的分布式相似度检索服务

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L16: 🐦 Milvus is a high-performance vector database built for scale. It powers AI applications by efficiently organizing
> L134:  Milvus integrates with a comprehensive suite of AI development tools, such as LangChain, LlamaIndex, OpenAI and H
> L92: Milvus is trusted by AI developers to build applications such as text and image search, Retrieval-Augmented Generat

## 星数曲线

```mermaid
xychart-beta
    title "milvus-io/milvus 星数(近 27 点)"
    x-axis ["2026-11-28", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05", "2026-12-06", "2026-12-07", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-14", "2026-12-15", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21", "2026-12-22", "2026-12-23", "2026-12-24", "2026-12-25", "2026-12-26", "2026-12-27"]
    y-axis "stars" 46732 --> 46977
    line [46752, 46755, 46756, 46771, 46793, 46801, 46810, 46815, 46819, 46829, 46844, 46854, 46851, 46858, 46869, 46876, 46887, 46899, 46910, 46911, 46916, 46923, 46931, 46940, 46949, 46955, 46957]
```

2026-11-28 46,752 → 2026-12-27 46,957（+205）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-26 · 置信度 high · 依据 README sha `dd8a076b3b12` · [字段定义](../../DATASET.md)*
