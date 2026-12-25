# integrallis/vectors

⭐ 18 · Java · Apache-2.0 · 推送 2026-12-23 · [GitHub](https://github.com/integrallis/vectors) · [官网](https://integrallis.github.io/vectors/) · 组织维护

**JVM 应用内嵌的向量搜索与持久化库，免独立向量数据库**

面向 Java/JVM 应用的嵌入式向量搜索库：在进程内提供索引化相似度搜索、持久化本地状态与元数据过滤，无需部署独立向量数据库服务。基于 JDK Vector API 实现 SIMD 距离核，支持 HNSW/Vamana/IVF-Flat/IVF-PQ 索引与八种量化器，采用代际 mmap 存储引擎做原子提交与恢复；提供 Spring AI、LangChain4j、Spring Boot 自动配置适配器。运行需 JDK 25 及 incubator Vector API 启动参数；分布式/GPU 模块采用 FSL-1.1-ALv2 许可。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 进程内嵌入式向量搜索与代际原子持久化，无需独立向量数据库服务
- HNSW、Vamana、IVF-Flat、IVF-PQ 索引与 SQ8/RaBitQ 等八种量化器
- 基于 JDK Vector API 的 SIMD 距离核，附带 JMH 基准与确定性 recall 门禁
- Spring AI、LangChain4j、Spring Boot 自动配置等一等适配器

## 适用场景

- 为 JVM 应用添加可持久化、可索引的本地向量检索层
- 在 Spring AI 或 LangChain4j 的 RAG 流程中作为向量存储后端
- 单进程部署场景下替代运维独立向量数据库服务

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L14: Embedded vector search and persistence for Java 25.
> L17: and metadata filtering in-process — no separate vector-database service. It is
> L20: first-class Spring AI and LangChain4j adapters.

## 星数曲线

```mermaid
xychart-beta
    title "integrallis/vectors 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 17 --> 19
    line [18, 18]
```

2026-11-26 18 → 2026-12-25 18（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-21 · 置信度 high · 依据 README sha `8a66dacaba96` · [字段定义](../../DATASET.md)*
