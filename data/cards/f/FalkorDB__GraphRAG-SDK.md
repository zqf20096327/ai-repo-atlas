# FalkorDB/GraphRAG-SDK

⭐ 1,048 · Python · Apache-2.0 · 推送 2026-12-30 · [GitHub](https://github.com/FalkorDB/GraphRAG-SDK) · [官网](https://www.falkordb.com/) · 组织维护

**基于 FalkorDB 的 GraphRAG SDK：文档入图生成带引用的回答**

FalkorDB 官方的 GraphRAG 开发套件，覆盖文档加载分块、实体关系抽取、实体去重、向量与全文混合检索、文本到 Cypher 查询与回答生成的完整流水线。回答可附带 MENTIONED_IN 溯源边追踪到源文本块，应用可据此校验声明或在证据不足时拒答。提供增量更新原语（update/delete/apply_changes）与幂等崩溃恢复，支持多租户与可插拔 LLM/嵌入器接口。以 Python 包发布，要求 Python 3.10+ 与 FalkorDB 4.20+ 服务端。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `self-host` | docker 或自建部署 |
| 模型依赖 | — | README 未给出锁定关系 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 抽取-去重-检索-生成流水线，带 MENTIONED_IN 溯源边与证据不足拒答机制
- 增量更新原语：SHA-256 短路、孤立实体清理、按变更规模而非图规模计费
- 支持自定义本体声明、演化与从原始文档发现本体
- 提供 12 个示例工程及面向 Claude Code/Cursor 等 agent 的 graphrag-mcp 服务

## 适用场景

- 把一批文档构建成知识图谱并做带引用的问答
- 在 CI 中随 PR 合并对图做增量同步
- 为自有 agent 提供带证据编号的图谱检索工具
- 需要溯源与拒答能力的医疗/企业知识问答应用

## 场景标签

`知识图谱` `RAG` · 领域:知识与检索

## 证据(README 行号)

> L16: Most GraphRAG systems work in demos and break under production constraints. GraphRAG SDK was built from real deploy
> L74: pip install "graphrag-sdk[litellm]"

## 星数曲线

```mermaid
xychart-beta
    title "FalkorDB/GraphRAG-SDK 星数(近 13 点)"
    x-axis ["2026-12-02", "2026-12-03", "2026-12-04", "2026-12-06", "2026-12-10", "2026-12-12", "2026-12-13", "2026-12-16", "2026-12-18", "2026-12-20", "2026-12-22", "2026-12-30", "2026-12-31"]
    y-axis "stars" 1038 --> 1050
    line [1039, 1042, 1043, 1044, 1045, 1046, 1047, 1048, 1049, 1048, 1047, 1048, 1048]
```

2026-12-02 1,039 → 2026-12-31 1,048（+9）


---
*卡片 v1 · prompt 1.4 · 生成 2026-12-27 · 置信度 mid · 依据 README sha `b2b83ac20bc7` · [字段定义](../../DATASET.md)*
