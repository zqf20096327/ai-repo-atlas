# The-OpenROAD-Project/ORAssistant

⭐ 52 · Python · GPL-3.0 · 推送 2026-12-03 · [GitHub](https://github.com/The-OpenROAD-Project/ORAssistant) · 组织维护

**OpenROAD EDA 工具的 RAG 问答助手，解答文档与常见问题**

面向 OpenROAD 及 OpenROAD-flow-scripts 用户的聊天助手：将 OpenROAD/ORFS 文档、manpages、OpenSTA/Yosys/Klayout 文档切块嵌入 FAISS 向量库，采用混合检索加 cross-encoder 重排序，并通过 langgraph 的路由 LLM 将查询分发到 7 类 retriever 工具后生成回答。系统分 backend（FastAPI 端点）、frontend（Streamlit）、evaluation 三组件，对话持久化依赖 PostgreSQL，后端经 Alembic 管理数据库迁移；数据可本地爬取构建或从 Hugging Face 拉取预构建 RAG 数据集。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 混合检索（向量+语义）与 cross-encoder 重排序的 RAG 架构
- langgraph 路由 LLM 按查询类型分发到 7 个 retriever 工具
- 支持 HF/Google GenAI/Vertex AI 三种嵌入来源配置
- 提供 human evaluation 界面与 LLM judge 评测流程

## 适用场景

- 快速解决 OpenROAD/ORFS 安装与常见报错问题
- 从 OpenROAD 文档和用户指南中获取摘要式回答
- 检索 OpenSTA、Yosys、Klayout 相关工具文档

## 场景标签

`RAG` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: The OpenROAD chat assistant aims to provide easy and quick access to information regarding tools, responses to quest
> L173: OpenROAD documentation, OpenROAD-flow-scripts documentation, manpages and OpenSTA documentation is chunked and emb
> L196: The `langgraph` framework has been used to make effective use of the multiple retriever tools. Upon receiving a qu

## 星数曲线

```mermaid
xychart-beta
    title "The-OpenROAD-Project/ORAssistant 星数(近 6 点)"
    x-axis ["2026-11-02", "2026-11-10", "2026-11-12", "2026-11-16", "2026-12-04", "2026-12-05"]
    y-axis "stars" 47 --> 53
    line [48, 49, 50, 51, 52, 52]
```

2026-11-02 48 → 2026-12-05 52（+4）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-01 · 置信度 high · 依据 README sha `f91c42877f47` · [字段定义](../../DATASET.md)*
