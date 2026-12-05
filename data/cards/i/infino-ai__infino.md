# infino-ai/infino

⭐ 199 · Rust · Apache-2.0 · 推送 2026-12-04 · [GitHub](https://github.com/infino-ai/infino) · [官网](http://infino.ai) · 组织维护

**面向 agent 的检索库：Parquet 内嵌全文/向量/SQL 索引**

Rust 编写的内嵌检索库，全文、向量、图（可选 feature）与 SQL 索引存放于 Parquet 文件，数据可存本地磁盘或对象存储（S3/GCS/Azure），同一份数据支持 BM25、向量、混合（RRF 融合）与 SQL 查询，DuckDB/pyarrow/DataFusion 可直接读取。面向构建 agent 的开发者，用于 agent 记忆、语料存储与检索；搜索函数以 SQL 表形式暴露，混合检索与 SQL 可合并为单条查询。提供 Python/Node.js/Rust 绑定，无守护进程与集群；Lucene 的模糊匹配、高亮、地理查询等功能不支持。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- BM25 与向量索引内嵌于 Parquet 文件，普通 Parquet 读取器可直接打开
- 搜索函数是 SQL 表：关键词、向量、混合检索与 SQL 合并为一条语句
- 无守护进程、无集群、无锁服务，写追加式不可变文件加原子 manifest 提交
- 提供 MCP server、CLI、OpenSearch 插件等周边组件

## 适用场景

- 为 agent 提供记忆与语料的混合检索层
- 在对象存储上以单库形态替代独立检索服务部署
- 通过 infino-mcp 给 Claude Code/Cursor 等客户端接入检索能力
- 用 SQL 一条语句完成关键词+语义+过滤+聚合的复合查询

## 场景标签

`Agent 记忆` `向量数据库` `语义搜索` · 领域:Agent 开发

## 证据(README 行号)

> L11: **Infino is a retrieval library for agents. Its full-text and vector
> L109: Infino is a powerful agent data layer. Hybrid search and SQL allow more expressive
> L172: - No daemon, no cluster, no lock service is necessary. Infino writes append-only, immutable

## 星数曲线

```mermaid
xychart-beta
    title "infino-ai/infino 星数(近 14 点)"
    x-axis ["2026-11-02", "2026-11-06", "2026-11-08", "2026-11-11", "2026-11-12", "2026-11-13", "2026-11-23", "2026-11-26", "2026-11-27", "2026-11-28", "2026-12-02", "2026-12-03", "2026-12-04", "2026-12-05"]
    y-axis "stars" 133 --> 205
    line [142, 139, 152, 154, 156, 157, 158, 162, 166, 167, 172, 194, 198, 199]
```

2026-11-02 142 → 2026-12-05 199（+57）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-05 · 置信度 high · 依据 README sha `37e88cf46da1` · [字段定义](../../DATASET.md)*
