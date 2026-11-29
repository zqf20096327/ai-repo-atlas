# oracle/vecdb-python-sdk

⭐ 73 · Python · UPL-1.0 · 推送 2026-11-27 · [GitHub](https://github.com/oracle/vecdb-python-sdk) · [官网](https://docs.oracle.com/en/cloud/paas/autonomous-vector-database/vcapi/quickstart.html) · 组织维护

**在 Oracle AI 数据库上用 Python 构建向量检索与 RAG 应用**

Oracle 官方发布的 Python SDK，将向量搜索、嵌入与 RAG 能力接入 Oracle AI Database（23.26.3+，需 ORDS），使向量与业务数据同库存储，支持语义相似度与关系、空间过滤组合查询。内置集成嵌入（也可自带向量）、默认自动创建 HNSW 向量索引、可调索引与嵌入参数，附示例应用（FastAPI+React、Streamlit）与实操 notebook，通过 PyPI 以 pip/uv 安装。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `viral` | UPL-1.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 语义搜索与元数据、空间过滤组合查询
- 集成嵌入与自带向量（BYOV）两种模式
- 默认自动创建向量索引，可调 HNSW 参数
- 官方示例应用与实操 notebook（搜索诊断、批量加载、索引管理）

## 适用场景

- 在已有 Oracle 数据库上叠加语义检索而无需引入独立向量库
- 搭建基于文档的 RAG 问答机器人
- 结合地理位置与语义条件的应用（如公园查询）
- 对代码库按含义进行语义检索

## 场景标签

`RAG` `向量数据库` `语义搜索` · 领域:知识与检索

## 证据(README 行号)

> L3: **Build vector search, RAG, and AI applications on Oracle AI Database - from Python.**
> L106: Oracle VecDB lets Python applications use vector search alongside relational, spatial, and all other capabilities 
> L112: - 🤖 Build RAG applications and AI agents

## 星数曲线

```mermaid
xychart-beta
    title "oracle/vecdb-python-sdk 星数(近 7 点)"
    x-axis ["2026-10-27", "2026-10-28", "2026-10-29", "2026-11-06", "2026-11-08", "2026-11-12", "2026-11-29"]
    y-axis "stars" 69 --> 74
    line [70, 71, 72, 70, 72, 73, 73]
```

2026-10-27 70 → 2026-11-29 73（+3）


---
*卡片 v1 · prompt 1.4 · 生成 2026-11-29 · 置信度 high · 依据 README sha `4fe836f28a88` · [字段定义](../../DATASET.md)*
