# 4alldb/4alldb

⭐ 3 · Rust · AGPL-3.0 · 推送 2026-12-20 · [GitHub](https://github.com/4alldb/4alldb) · [官网](https://4alldb.com) · 个人维护

**面向 AI 工程师的四合一单节点数据库，存储文档/向量/图/二进制原子记录**

单节点数据库服务器，每条记录原子性地包含 JSON 文档、内置向量、属性图与可选二进制文件，用统一查询语言 4QL 通过 TCP 或 HTTP 访问。内置离线 CPU 多语言嵌入模型，提供 Merkle 证据日志、ML-DSA-65 签名检查点与离线可验证的 PROVE 证明包。面向构建 RAG、GraphRAG、agent memory 的开发者。当前为 0.6.2 版本，仅单节点，无复制/分片、无静态加密、无多语句事务。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | AGPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | `cpu-ok` | |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 记录四部分 (D,V,G,B) 原子写入，单一 4QL 查询语言
- 内置离线 CPU 嵌入模型，向量携带模型版本并支持 REINDEX 迁移
- append-only Merkle 日志、ML-DSA-65 签名检查点、PROVE 包离线验证
- agent-ready JSON 输出、稳定错误码、OpenAPI HTTP 契约

## 适用场景

- 为 RAG/GraphRAG 应用做混合语义与词法检索
- 构建可审计的 agent memory 与证据链系统
- 自托管/离线环境下本地管理 PDF、Markdown 与二进制文件检索

## 场景标签

`向量数据库` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L23: 4allDB is a self-contained, single-node database server for AI engineers and developers building retrieval-augmente
> L41: - **AI engineers building RAG / GraphRAG / agent memory:** hybrid semantic + lexical retrieval, graph relationships
> L42: - **Agent and automation developers:** deterministic JSON CLI and HTTP API, stable error codes, idempotent ingestio

## 星数曲线

```mermaid
xychart-beta
    title "4alldb/4alldb 星数(近 2 点)"
    x-axis ["2026-12-21", "2026-12-26"]
    y-axis "stars" 2 --> 4
    line [3, 3]
```

2026-12-21 3 → 2026-12-26 3（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-20 · 置信度 high · 依据 README sha `4424123fc448` · [字段定义](../../DATASET.md)*
