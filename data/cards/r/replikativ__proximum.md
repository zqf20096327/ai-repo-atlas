# replikativ/proximum

⭐ 34 · Clojure · Apache-2.0 · 推送 2026-12-24 · [GitHub](https://github.com/replikativ/proximum) · [官网](https://datahike.io/proximum) · 组织维护

**面向 Clojure/Java 开发者的可版本化向量数据库库**

以嵌入式库形式运行于 JVM 的向量数据库，提供 HNSW 最近邻检索，并叠加 Git 式版本控制机制：每次 sync 创建提交、支持任意历史快照查询（time travel）、copy-on-write 分支与结构共享。支持元数据附加、ID 过滤的多租户检索、压缩与垃圾回收、SHA-512 防篡改审计哈希。存储后端可插拔（内存、文件、S3 等）。通过 Spring AI 与 LangChain4j 集成包接入 Java 应用，README 明确面向 RAG、语义搜索与 ML 实验场景。需 Java 22+ 及指定 JVM 启动参数。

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

- Git 式版本控制：提交、分支、合并、历史快照查询
- copy-on-write 分支配合文件系统 reflink 共享向量存储
- 纯 JVM 实现，SIMD 加速检索，无原生依赖
- 提供 Spring AI 与 LangChain4j 官方集成

## 适用场景

- 为 Spring Boot RAG 应用提供可版本管理的向量存储
- 对不同 embedding 模型做 A/B 测试与可复现检索实验
- 需要审计轨迹与防篡改提交哈希的合规场景
- 在 Clojure 项目中嵌入向量检索能力

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L11: A high-performance, embeddable vector database for Clojure and Java with **Git-like versioning** and **copy-on-writ
> L24: Perfect for **RAG applications**, **semantic search**, and **ML experimentation** where you need to track versions,
> L261: ### Spring AI

## 星数曲线

```mermaid
xychart-beta
    title "replikativ/proximum 星数(近 2 点)"
    x-axis ["2026-11-27", "2026-12-26"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-27 34 → 2026-12-26 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-25 · 置信度 high · 依据 README sha `6b3b038d06ed` · [字段定义](../../DATASET.md)*
