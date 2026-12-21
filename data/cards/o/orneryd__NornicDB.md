# orneryd/NornicDB

⭐ 949 · Go · MIT · 推送 2026-12-20 · [GitHub](https://github.com/orneryd/NornicDB) · 个人维护

**兼容 Neo4j 的图+向量+历史版本数据库**

Go 实现的分布式图数据库，融合 Cypher 查询、图遍历、向量检索（HNSW）与 MVCC 历史读取；支持 Bolt、HTTP 与 gRPC 接口，可嵌入 Go 应用。提供 schema、托管 embedding、重排序与 LLM 集成、静态加密（AES-256）等能力。安装途径包括 Docker、Homebrew、macOS .pkg 安装包与源码构建，支持 CPU 与 CUDA/Metal/Vulkan GPU 加速。MIT 许可，附防御性专利授权。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-enhanced` | 去掉 AI 部分产品仍成立 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `desktop` | 安装包/桌面程序 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `medium` | 含编译或系统依赖之一 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 兼容 Neo4j Bolt/Cypher 与 Qdrant gRPC，可无损切换
- 图+向量+全文混合检索，MVCC 历史读取
- CPU/CUDA/Metal/Vulkan 多后端与多架构镜像
- 支持静态加密与 KMS 配置，可嵌入 Go 应用

## 适用场景

- 将现有 Neo4j/Qdrant 工作负载迁移到统一数据库
- 为 AI 应用提供带历史版本的图+向量存储
- 在 GPU 主机上运行低延迟向量检索服务

## 场景标签

`向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L71: NornicDB is a graph database that combines Cypher queries, graph traversal, vector search, and historical reads. It
> L89: - Vector search, memory policies, and agent integration.

## 星数曲线

```mermaid
xychart-beta
    title "orneryd/NornicDB 星数(近 17 点)"
    x-axis ["2026-11-22", "2026-11-23", "2026-11-25", "2026-11-26", "2026-11-29", "2026-11-30", "2026-12-02", "2026-12-04", "2026-12-09", "2026-12-10", "2026-12-12", "2026-12-16", "2026-12-17", "2026-12-18", "2026-12-19", "2026-12-20", "2026-12-21"]
    y-axis "stars" 932 --> 950
    line [933, 935, 936, 935, 936, 938, 937, 936, 937, 938, 940, 944, 945, 946, 948, 949, 949]
```

2026-11-22 933 → 2026-12-21 949（+16）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `b2d6fcdd8161` · [字段定义](../../DATASET.md)*
