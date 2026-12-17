# datastax/jvector

⭐ 1,760 · Java · Apache-2.0 · 推送 2026-12-17 · [GitHub](https://github.com/datastax/jvector) · [官网](https://datastax.github.io/jvector/) · 组织维护

**Java 语言的近似最近邻向量搜索库，构建可增量更新的图索引**

JVector 是 Datastax 维护的 Java 库，用于近似最近邻（ANN）向量搜索：图索引在每层结合 HNSW 式层级与 Vamana 算法，支持并发与增量构建，可从磁盘以压缩向量检索。搜索分两遍执行：先用 PQ/ASH/BQ 等量化码遍历图，再用全精度或 NVQ 向量重排。面向需要在 Java 应用中嵌入向量搜索的开发者；提供 Maven Central 依赖、示例程序与教程，Linux 上可通过原生 SIMD 库加速。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `high` | 编译与系统依赖俱全 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- HNSW+Vamana 图索引，支持并发与增量构建、磁盘检索
- 多种量化器：PQ（稳定默认）、BQ、实验性 ASH、NVQ 重排
- 原生 SIMD 加速（Java 22+，Linux x86-64/AArch64），兼容 Java 11 运行
- 流式构建与队列化批量查询 API，面向数据库集成

## 适用场景

- 在 Java 应用中嵌入大规模向量相似度检索
- 内存放不下全精度向量时用量化码构建与索引服务
- 数据库集成场景下的批量向量查询投影

## 场景标签

`向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: JVector is a Java library for approximate nearest neighbor (ANN) vector search. It builds graph
> L8: builds indexes faster. JVector targets newer JVMs, using native SIMD kernels on Java 22 and later,

## 星数曲线

```mermaid
xychart-beta
    title "datastax/jvector 星数(近 10 点)"
    x-axis ["2026-11-18", "2026-11-19", "2026-11-20", "2026-11-21", "2026-11-27", "2026-11-29", "2026-12-09", "2026-12-13", "2026-12-14", "2026-12-17"]
    y-axis "stars" 1757 --> 1761
    line [1758, 1759, 1760, 1759, 1760, 1759, 1758, 1759, 1760, 1760]
```

2026-11-18 1,758 → 2026-12-17 1,760（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-08 · 置信度 high · 依据 README sha `db646bb66aa2` · [字段定义](../../DATASET.md)*
