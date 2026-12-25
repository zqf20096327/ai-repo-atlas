# pingcap/pytidb

⭐ 34 · Python · Apache-2.0 · 推送 2026-12-09 · [GitHub](https://github.com/pingcap/pytidb) · [官网](https://docs.pingcap.com/ai) · 组织维护

**给 AI 应用与 Agent 开发者的 TiDB Python 数据 SDK**

TiDB 的 Python SDK，面向构建 AI 应用与 Agent 的开发者，将向量搜索、全文搜索、混合搜索统一在同一查询接口下；提供自动嵌入、多模态数据（文本/图像）存储、文本与图像相互检索、过滤与可选重排、事务管理，并支持结构化与非结构化数据的联接查询。通过 pip 安装，连接 TiDB Cloud 使用；README 提示 API 处于快速迭代中，建议固定版本安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | `idea` | |

## 能力要点

- 统一向量/全文/混合三种搜索模式
- 自动嵌入文本字段并存储向量，支持文本与图像检索
- $eq/$gt/$in 等操作符的过滤与可选 reranker
- 完整事务管理与结构化+非结构化数据联接

## 适用场景

- 为 RAG 应用存储和检索文本块
- 按语义或关键词混合检索业务数据
- 以自然语言或参考图检索相似图片
- 在事务一致性要求下联接向量与结构化数据

## 场景标签

`RAG` `语义搜索` `向量数据库` · 领域:知识与检索

## 证据(README 行号)

> L21: **Python SDK for TiDB AI**: A unified data platform empowering developers to build next-generation AI applications.
> L23: - 🔍 **Unified Search Modes**: Vector · Full‑Text · Hybrid
> L164: - 🔌 Built-in MCP support

## 星数曲线

```mermaid
xychart-beta
    title "pingcap/pytidb 星数(近 2 点)"
    x-axis ["2026-11-26", "2026-12-25"]
    y-axis "stars" 33 --> 35
    line [34, 34]
```

2026-11-26 34 → 2026-12-25 34（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-19 · 置信度 high · 依据 README sha `a9816604cfb9` · [字段定义](../../DATASET.md)*
