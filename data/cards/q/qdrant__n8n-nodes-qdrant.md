# qdrant/n8n-nodes-qdrant

⭐ 78 · TypeScript · MIT · 推送 2026-12-22 · [GitHub](https://github.com/qdrant/n8n-nodes-qdrant) · [官网](https://qdrant.tech) · 组织维护

**在 n8n 工作流中操作 Qdrant 向量数据库的官方节点**

Qdrant 官方发布的 n8n 社区节点，用于在工作流中通过 REST API 对接 Qdrant 向量搜索引擎。操作覆盖集合管理（创建/更新/删除/存在性检查）、点的读写（upsert、批量更新、计数、滚动遍历）、向量更新与删除、相似度搜索（单次/批量/分组/距离矩阵）以及 Payload 的设置、覆盖、索引与统计。使用前需配置 Qdrant 实例的 REST URL，鉴权时可选填 API Key。安装遵循 n8n 社区节点文档。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | MIT |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 提供集合、点、向量、Payload 四类共 20 余种操作
- 支持批量向量搜索、分组搜索与距离矩阵计算
- 通过 REST URL 与可选 API Key 配置凭据

## 适用场景

- 在 n8n 工作流中存取和管理向量数据
- 将向量相似度搜索嵌入自动化流程
- 批量维护 Qdrant 集合与 Payload 索引

## 场景标签

`工作流自动化` `向量数据库` · 领域:效率与自动化

## 证据(README 行号)

> L5: This is the official n8n node for interfacing with Qdrant.
> L7: Qdrant is a vector similarity search engine that provides a production-ready service with a convenient API to store,

## 星数曲线

```mermaid
xychart-beta
    title "qdrant/n8n-nodes-qdrant 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 77 --> 79
    line [78, 78]
```

2026-11-26 78 → 2026-12-25 78（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-17 · 置信度 high · 依据 README sha `e3fe8fada473` · [字段定义](../../DATASET.md)*
