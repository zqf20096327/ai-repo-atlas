# The-OpenROAD-Project/ORAssistant

⭐ 53 · Python · GPL-3.0 · 推送 2026-12-23 · [GitHub](https://github.com/The-OpenROAD-Project/ORAssistant) · 组织维护

**为 OpenROAD 用户提供文档问答的 RAG 聊天助手**

ORAssistant 是 OpenROAD 及其 OpenROAD-flow-scripts 的聊天助手，对官方文档、manpages、OpenSTA/Yosys/Klayout 文档进行分块嵌入，构建 FAISS 向量库；采用混合检索加 cross-encoder 重排序，基于 langgraph 的路由 LLM 将查询分发至 7 类检索工具后生成回答。前后端分离（FastAPI 后端 + Streamlit 前端），PostgreSQL 持久化会话，另含人工评测界面与 LLM judge 评测 CI。需要配置 API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-native` | 本体是模型或模型工具 |
| 许可风险 | `viral` | GPL-3.0 |
| 部署形态 | `None` |  |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 7 类检索工具按查询类型路由（通用信息/工具命令/安装/报错等）
- 混合检索 + cross-encoder 重排序的 RAG 架构
- Docker Compose 一键部署，后端/前端可分离托管
- 内置人工评测界面与 LLM judge 评测工作流

## 适用场景

- 解答 OpenROAD 安装与常见故障问题
- 从 OpenROAD 文档与用户指南中快速摘要回答
- 按报错信息定位 OR/ORFS 的错误说明
- 对 RAG 回答质量做人工或 judge 模型评测

## 场景标签

`RAG` `文档问答` `模型评测` · 领域:评测与运维

## 证据(README 行号)

> L9: The OpenROAD chat assistant aims to provide easy and quick access to information regarding tools, responses to quest
> L173: OpenROAD documentation, OpenROAD-flow-scripts documentation, manpages and OpenSTA documentation is chunked and emb
> L196: The `langgraph` framework has been used to make effective use of the multiple retriever tools. Upon receiving a qu

## 星数曲线

```mermaid
xychart-beta
    title "The-OpenROAD-Project/ORAssistant 星数(近 4 点)"
    x-axis ["2026-11-25", "2026-12-04", "2026-12-14", "2026-12-24"]
    y-axis "stars" 50 --> 54
    line [51, 52, 53, 53]
```

2026-11-25 51 → 2026-12-24 53（+2）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-24 · 置信度 high · 依据 README sha `30f9b4fde06f` · [字段定义](../../DATASET.md)*
