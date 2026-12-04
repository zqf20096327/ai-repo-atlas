# ganochenkodg/qdrant-operator

⭐ 82 · JavaScript · MIT · 推送 2026-12-02 · [GitHub](https://github.com/ganochenkodg/qdrant-operator) · 个人维护

**为开发者提供 Kubernetes 上 Qdrant 向量数据库集群的自动化运维**

一个管理 Qdrant 向量数据库的 Kubernetes operator，通过 QdrantCluster 和 QdrantCollection 两个 CRD 声明式创建单节点/多节点集群并扩缩容，管理集合的分片、副本、向量索引与量化配置，支持 API key 与 JWT RBAC 认证、TLS 加密、快照备份到 S3 兼容存储，以及基于 Lease 选主的高可用模式。运行要求 Kubernetes 1.26+，通过 kubectl 应用 CRD 与部署清单安装；README 声明项目仍在开发中，可能与 Qdrant 版本相关，且与 Qdrant 官方无隶属关系。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 通过 CRD 声明式创建、扩缩容单节点/多节点 Qdrant 集群
- 支持 API key 与 JWT RBAC 认证及 TLS 加密
- 集合级快照备份到 S3 兼容存储，支持定时快照
- 基于 Lease 选主的高可用 operator 模式

## 适用场景

- 在 Kubernetes 集群中声明式部署和运维 Qdrant 向量数据库
- 为 RAG 应用托管向量检索后端并自动管理集合
- 需要对向量数据库做 TLS 加密、认证与 S3 快照备份的场景

## 场景标签

 · 领域:云原生/向量数据库基础设施

## 证据(README 行号)

> L3:  Kubernetes operator for the Qdrant Vector Database.
> L19: - Creation of single-node and multi-node Qdrant clusters (tested up to Qdrant `v1.20.2`), cluster scaling.
> L30: To run the operator you need Kubernetes version 1.26+.

## 星数曲线

```mermaid
xychart-beta
    title "ganochenkodg/qdrant-operator 星数(近 7 点)"
    x-axis ["2026-11-25", "2026-11-26", "2026-11-27", "2026-11-29", "2026-11-30", "2026-12-03", "2026-12-04"]
    y-axis "stars" 53 --> 84
    line [55, 69, 68, 67, 64, 67, 82]
```

2026-11-25 55 → 2026-12-04 82（+27）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `65e1fa3b3f8a` · [字段定义](../../DATASET.md)*
