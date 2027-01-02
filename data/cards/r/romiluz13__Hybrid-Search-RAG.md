# romiluz13/Hybrid-Search-RAG

⭐ 68 · Python · Apache-2.0 · 推送 2026-12-31 · [GitHub](https://github.com/romiluz13/Hybrid-Search-RAG) · 个人维护

**在 MongoDB 上提供混合检索、知识库与 Agent 记忆的 Python 包**

将文本、向量、图关系、对话与记忆存于同一 MongoDB 数据库，由 MongoDB 生成嵌入、合并检索并遍历图，代码无需在多个存储间复制数据。提供 CLI（ingest/ask/serve/eval）、Python API 与 MCP 服务器（默认只读）。带租户隔离、引用校验（剔除模型编造的引用）与原子可见的 ingest；文档含 nDCG 基准数据。需 Python 3.12+、Docker 与 Voyage API key。

## 筛选速览

| 维度 | 判定 | 备注 |
|---|---|---|
| AI 角色 | `ai-ecosystem` | LLM/agent 周边工具 |
| 许可风险 | `permissive` | Apache-2.0 |
| 部署形态 | `library` | 以包/库形式分发 |
| 模型依赖 | local-ok | 支持本地模型 |
| 硬件要求 | — | 无带数字的原话,不猜 |
| 安装摩擦 | `low` | 无编译、无系统依赖或容器化 |
| 成熟度 | — | 结构信号不足 |

## 能力要点

- 文本/向量/图/记忆单库存放，混合检索由 MongoDB 完成
- 通过 MCP 供任意客户端检索知识库、沿关系遍历并回忆记忆
- 引用校验机制：剔除答案中模型编造的引用
- 内置 nDCG@10 基准与 eval 命令，可复现测量

## 适用场景

- 为知识库文档搭建带引用来源的问答服务
- 给 AI agent 添加可检索的长期记忆
- 在多租户环境下做带隔离的混合检索

## 场景标签

`RAG` `Agent 记忆` · 领域:Agent 开发

## 证据(README 行号)

> L3: **Hybrid search, knowledge bases and agent memory on MongoDB, in one small Python package.**
> L59: claude mcp add hybridrag -- hybridrag mcp

## 星数曲线

```mermaid
xychart-beta
    title "romiluz13/Hybrid-Search-RAG 星数(近 2 点)"
    x-axis ["2026-12-26", "2027-01-02"]
    y-axis "stars" 67 --> 69
    line [68, 68]
```

2026-12-26 68 → 2027-01-02 68（+0）


---
*卡片 v1 · prompt 1.4 · 生成 2027-01-01 · 置信度 high · 依据 README sha `4c3cc65ea7a2` · [字段定义](../../DATASET.md)*
