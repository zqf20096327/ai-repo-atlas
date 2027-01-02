# replikativ/proximum

⭐ 34 · Clojure · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/replikativ/proximum) · [官网](https://datahike.io/proximum) · 组织维护

**面向 Clojure/Java 开发者的可版本化向量数据库**

纯 JVM 实现的嵌入式向量数据库，在 HNSW 近邻搜索之上提供类 Git 的版本管理：每次 sync 产生提交、可查询历史快照、支持写时复制分支与 SHA-512 防篡改审计。存储后端可插拔（内存、文件、S3 等），支持过滤搜索、元数据、压缩与垃圾回收。通过 Spring AI 与 LangChain4j 提供集成包，README 给出基准测试数据，当前处于 Early Beta 阶段，API 在 1.0 前可能变化。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | `idea` | |

## 能力要点

- 类 Git 版本化：提交、时间旅行查询、写时复制分支
- 纯 JVM 无原生依赖，SIMD 加速（Java Vector API）
- 提供 Spring AI 与 LangChain4j 集成
- 可插拔存储后端（内存/文件/S3）

## 适用场景

- 为 RAG 应用提供可版本化的向量存储
- A/B 测试不同 embedding 模型并保持结果可复现
- 需要审计追溯的知识管理/语义搜索场景

## 场景标签

`RAG` `语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: A high-performance, embeddable vector database for Clojure and Java with **Git-like versioning** and **copy-on-writ
> L24: Perfect for **RAG applications**, **semantic search**, and **ML experimentation** where you need to track versions,
> L373: - **Java**: 22+ (Foreign Memory API finalized in Java 22)

## 星数曲线

```mermaid
xychart-beta
    title "replikativ/proximum 星数(近 2 点)"
    x-axis ["2026-12-03", "2027-01-02"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-12-03 34 → 2027-01-02 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-02 · 置信度 high · 依据 README sha `a52adf7f3e29` · [字段定义](../../DATASET.md)*
